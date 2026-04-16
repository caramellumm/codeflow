# Java Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add comprehensive Java 8-25 support to CodeFlow with tree-sitter WASM parsing, security scanning, pattern detection, layer detection, dead code filtering, and syntax highlighting.

**Architecture:** All changes go in the single `index.html` file. tree-sitter-java.wasm is loaded as a second parser instance alongside the existing Python parser. Java uses AST-based extraction and call detection (both phases), with regex-based security/pattern/layer detection.

**Key existing helpers** (already in `index.html`, used throughout this plan):
- `addFn(fnObj)` (line 969-975): Adds a function/entity to the extraction results. Deduplicates by `name@line` key. Expects object with fields: `name`, `file`, `line`, `code`, `isTopLevel`, `isExported`, `isClassMethod`, `type`, `className`, `decorators`.
- `extractCode(startLine, endLine)` (line 956-964): Returns a code snippet string from `startLine` to `endLine` (max 15 lines). Used for preview in the UI.
- `Parser.extractOtherLanguages(content, filename, addFn, extractCode)` (line 1469+): Regex fallback for non-JS/TS/Python languages. For Java it captures methods with access modifiers but misses classes, interfaces, generics, annotations.

**IMPORTANT: Dual `finishAnalysis()`**: The codebase has TWO copies of the analysis pipeline — GitHub (line 2467) and local (line 2739). ALL pipeline changes must be applied to BOTH copies.

**Tech Stack:** tree-sitter WASM (Java grammar), web-tree-sitter runtime (already loaded), React 18, D3.js 7.

**Spec:** `docs/superpowers/specs/2026-04-16-java-support-design.md`

---

### Task 1: Verify tree-sitter-java.wasm availability and load the Java parser

**Files:**
- Modify: `index.html:436-463` (`Parser` object — `_tsParser`, `_tsInitPromise`, `initTreeSitter`)

**Why:** Before any Java parsing can work, we need to load the tree-sitter Java grammar WASM alongside the existing Python one. This task adds a second parser instance.

- [ ] **Step 1: Verify WASM exists at CDN**

Open in browser or curl to confirm the file is available:
```
https://cdn.jsdelivr.net/npm/tree-sitter-wasms@0.1.13/out/tree-sitter-java.wasm
```
If this returns 404, try `tree-sitter-wasms@0.1.14` or later. Note the working version.

- [ ] **Step 2: Add Java parser fields to Parser object**

In `index.html`, after line 438 (`_tsParser:null,`), add:

```javascript
_tsJavaParser:null,
_tsJavaInitPromise:null,
_javaCallCache:{},
```

- [ ] **Step 3: Add `initTreeSitterJava()` method**

After the `initTreeSitter` method (after line 463), add:

```javascript
initTreeSitterJava:async function(){
    if(this._tsJavaParser)return this._tsJavaParser;
    if(this._tsJavaInitPromise)return this._tsJavaInitPromise;
    this._tsJavaInitPromise=(async()=>{
        if(typeof TreeSitter==='undefined')return null;
        try{
            // TreeSitter.init() is idempotent — already called by Python parser init
            await TreeSitter.init({
                locateFile:function(scriptName){
                    return 'https://cdn.jsdelivr.net/npm/web-tree-sitter@0.25.10/'+scriptName;
                }
            });
            var parser=new TreeSitter();
            var Java=await TreeSitter.Language.load(
                'https://cdn.jsdelivr.net/npm/tree-sitter-wasms@0.1.13/out/tree-sitter-java.wasm'
            );
            parser.setLanguage(Java);
            this._tsJavaParser=parser;
            return parser;
        }catch(e){
            return null;
        }
    })();
    return this._tsJavaInitPromise;
},
```

- [ ] **Step 4: Start Java parser loading in both `finishAnalysis()` copies**

In `index.html` at line 2470 (GitHub `finishAnalysis`), after `Parser.initTreeSitter();`, add:
```javascript
Parser.initTreeSitterJava();
```

In `index.html` at line 2742 (local `finishAnalysis`), after `Parser.initTreeSitter();`, add:
```javascript
Parser.initTreeSitterJava();
```

- [ ] **Step 5: Await Java parser in both `finishAnalysis()` copies**

At line 2499 (GitHub), after `await Parser.initTreeSitter();`, add:
```javascript
await Parser.initTreeSitterJava();
```

At line 2770 (local), after `await Parser.initTreeSitter();`, add:
```javascript
await Parser.initTreeSitterJava();
```

- [ ] **Step 6: Clear Java call cache after analysis in both copies**

At line 2600 (GitHub), after `analyzed.forEach(function(f){f.content=null;});`, add:
```javascript
Parser._javaCallCache={};
```

Find the equivalent line in the local `finishAnalysis()` (around line 2860) and add the same.

- [ ] **Step 7: Verify by opening `index.html` in browser**

Open the browser console. There should be no errors on page load. The Java WASM loads lazily during analysis, not on page load.

---

### Task 2: Java function/entity extraction via tree-sitter AST (`extract()`)

**Files:**
- Modify: `index.html:977-1303` (`Parser.extract()`)

**Why:** This is the core parsing task. When a `.java` file is analyzed, tree-sitter parses it into an AST and we walk it to extract classes, interfaces, enums, records, methods, constructors, etc. — with full annotation and modifier tracking. We also cache call counts during this walk to avoid re-parsing in `findCalls()`.

- [ ] **Step 1: Add `isJava` detection in `extract()`**

At line 983, after `var isPython=ext.endsWith('.py')||...;`, add:
```javascript
var isJava=ext.endsWith('.java');
```

- [ ] **Step 2: Add Java extraction helper functions**

Before the `isJS||isTS` branch (around line 1007), add helper functions for Java AST walking. These go inside the `extract()` function scope:

```javascript
// Java AST helpers
function getJavaAnnotations(node){
    var anns=[];
    if(!node)return anns;
    for(var i=0;i<node.childCount;i++){
        var child=node.child(i);
        if(child.type==='modifiers'){
            for(var j=0;j<child.childCount;j++){
                var mod=child.child(j);
                if(mod.type==='marker_annotation'||mod.type==='annotation'){
                    var nameNode=mod.childForFieldName('name');
                    if(nameNode)anns.push(nameNode.text);
                }
            }
        }
    }
    return anns;
}

function getJavaModifiers(node){
    var mods=[];
    if(!node)return mods;
    for(var i=0;i<node.childCount;i++){
        var child=node.child(i);
        if(child.type==='modifiers'){
            for(var j=0;j<child.childCount;j++){
                var mod=child.child(j);
                if(mod.type!=='marker_annotation'&&mod.type!=='annotation'){
                    mods.push(mod.text);
                }
            }
        }
    }
    return mods;
}

function getJavaMethodType(mods,parentIsInterface){
    if(mods.indexOf('abstract')>=0)return 'abstract_method';
    if(mods.indexOf('static')>=0)return 'static_method';
    if(mods.indexOf('default')>=0&&parentIsInterface)return 'default_method';
    return 'method';
}

function walkJavaBody(bodyNode,className,parentIsInterface,isEnum,depth){
    if(!bodyNode)return;
    for(var i=0;i<bodyNode.childCount;i++){
        var child=bodyNode.child(i);
        var startLine=child.startPosition.row+1;
        var endLine=child.endPosition.row+1;

        if(child.type==='method_declaration'){
            var mods=getJavaModifiers(child);
            var anns=getJavaAnnotations(child);
            var nameNode=child.childForFieldName('name');
            if(nameNode){
                var mType=getJavaMethodType(mods,parentIsInterface);
                addFn({
                    name:className?className+'.'+nameNode.text:nameNode.text,
                    file:filename,line:startLine,
                    code:extractCode(startLine,endLine),
                    isTopLevel:false,
                    isExported:mods.indexOf('public')>=0,
                    isClassMethod:true,
                    type:mType,
                    className:className,
                    decorators:anns.length>0?anns:undefined
                });
            }
        }else if(child.type==='constructor_declaration'){
            var anns=getJavaAnnotations(child);
            var nameNode=child.childForFieldName('name');
            if(nameNode){
                addFn({
                    name:className?className+'.'+nameNode.text:nameNode.text,
                    file:filename,line:startLine,
                    code:extractCode(startLine,endLine),
                    isTopLevel:false,isExported:getJavaModifiers(child).indexOf('public')>=0,
                    isClassMethod:true,type:'constructor',
                    className:className,
                    decorators:anns.length>0?anns:undefined
                });
            }
        }else if(child.type==='compact_constructor_declaration'){
            var nameNode=child.childForFieldName('name');
            if(nameNode){
                addFn({
                    name:className?className+'.'+nameNode.text:nameNode.text,
                    file:filename,line:startLine,
                    code:extractCode(startLine,endLine),
                    isTopLevel:false,isExported:true,
                    isClassMethod:true,type:'compact_constructor',
                    className:className
                });
            }
        }else if(child.type==='static_initializer'){
            addFn({
                name:className?className+'.<static>':'<static>',
                file:filename,line:startLine,
                code:extractCode(startLine,endLine),
                isTopLevel:false,isExported:false,
                isClassMethod:true,type:'static_initializer',
                className:className
            });
        }else if(child.type==='class_declaration'||child.type==='interface_declaration'||
                 child.type==='enum_declaration'||child.type==='record_declaration'||
                 child.type==='annotation_type_declaration'){
            // Nested types — recurse
            walkJavaNode(child,depth+1,className);
        }
    }
}

function walkJavaNode(node,depth,parentClass){
    var nameNode=node.childForFieldName('name');
    if(!nameNode)return;
    var name=nameNode.text;
    var mods=getJavaModifiers(node);
    var anns=getJavaAnnotations(node);
    var startLine=node.startPosition.row+1;
    var endLine=node.endPosition.row+1;
    var isInterface=node.type==='interface_declaration';
    var isEnum=node.type==='enum_declaration';
    var type='class';
    if(isInterface)type='interface';
    else if(isEnum)type='enum';
    else if(node.type==='record_declaration')type='record';
    else if(node.type==='annotation_type_declaration')type='annotation_type';
    if(mods.indexOf('abstract')>=0&&type==='class')type='abstract_class';

    addFn({
        name:name,file:filename,line:startLine,
        code:extractCode(startLine,Math.min(startLine+15,endLine)),
        isTopLevel:depth===0,
        isExported:mods.indexOf('public')>=0,
        isClassMethod:false,
        type:type,
        decorators:anns.length>0?anns:undefined
    });

    var body=node.childForFieldName('body');
    walkJavaBody(body,name,isInterface,isEnum,depth);
}
```

- [ ] **Step 3: Add Java branch in `extract()` — before the `else` fallback**

At line 1299, before `}else{` (the other-languages fallback), insert the Java branch:

```javascript
}else if(isJava&&Parser._tsJavaParser){
    try{
        var tree=Parser._tsJavaParser.parse(content);
        var root=tree.rootNode;

        // Walk top-level declarations
        for(var i=0;i<root.childCount;i++){
            var child=root.child(i);
            if(child.type==='class_declaration'||child.type==='interface_declaration'||
               child.type==='enum_declaration'||child.type==='record_declaration'||
               child.type==='annotation_type_declaration'){
                walkJavaNode(child,0,null);
            }else if(child.type==='module_declaration'){
                var modName=child.childForFieldName('name');
                if(modName){
                    addFn({
                        name:modName.text,file:filename,
                        line:child.startPosition.row+1,
                        code:extractCode(child.startPosition.row+1,child.endPosition.row+1),
                        isTopLevel:true,isExported:true,isClassMethod:false,
                        type:'module'
                    });
                }
            }else if(child.type==='method_declaration'){
                // Java 21+ implicitly declared classes: methods at top level without a class wrapper
                var mods=getJavaModifiers(child);
                var anns=getJavaAnnotations(child);
                var nameNode=child.childForFieldName('name');
                if(nameNode){
                    addFn({
                        name:nameNode.text,file:filename,
                        line:child.startPosition.row+1,
                        code:extractCode(child.startPosition.row+1,child.endPosition.row+1),
                        isTopLevel:true,
                        isExported:mods.indexOf('public')>=0,
                        isClassMethod:false,
                        type:getJavaMethodType(mods,false),
                        decorators:anns.length>0?anns:undefined
                    });
                }
            }
        }

        // Note: call caching is done in findCalls() instead of here, because
        // at extract() time the global fnNames list isn't built yet (it's
        // constructed in finishAnalysis after ALL files are extracted).
        // The double-parse cost is acceptable since tree-sitter parsing is fast.

        tree.delete();
    }catch(e){
        // tree-sitter parse failed, fall through to regex fallback
        Parser.extractOtherLanguages(content,filename,addFn,extractCode);
    }
```

- [ ] **Step 4: Verify extraction works**

Open `index.html` in browser. Analyze a Java repo (e.g., `iluwatar/java-design-patterns` or any small Java project). Check the sidebar — Java classes and methods should appear as nodes in the tree. Verify in the console there are no errors.

---

### Task 3: Java call detection via tree-sitter AST (`findCalls()`)

**Files:**
- Modify: `index.html:1527-1807` (`Parser.findCalls()`)

**Why:** Accurate dependency detection. When we know which functions exist, we parse each Java file's AST to find where those functions are called — excluding definitions, imports, type references, and annotations.

- [ ] **Step 1: Add `isJava` detection in `findCalls()`**

At line 1544, after `var ext=definingFile?...`, add:
```javascript
var isJava=['java'].indexOf(ext)>=0;
```

- [ ] **Step 2: Add Java call detection branch**

After the VBA branch (around line 1547, after `var isVBA=...`), and before the Python branch (`if(isPython){`), the order should be Python first then JS. We'll add Java after the JS block closes (around line 1755, before the generic fallback). Insert:

```javascript
if(isJava&&Parser._tsJavaParser){
    // Check cache first (populated during extract)
    if(Parser._javaCallCache[definingFile]){
        return Parser._javaCallCache[definingFile];
    }
    try{
        var tree=Parser._tsJavaParser.parse(content);
        var root=tree.rootNode;
        var fnSet=new Set(fnNames);

        function isJavaDefName(node){
            var p=node.parent;
            if(!p)return false;
            // Declaration names
            if((p.type==='class_declaration'||p.type==='interface_declaration'||
                p.type==='enum_declaration'||p.type==='record_declaration'||
                p.type==='annotation_type_declaration'||p.type==='method_declaration'||
                p.type==='constructor_declaration'||p.type==='compact_constructor_declaration'||
                p.type==='enum_constant')&&
                p.childForFieldName('name')===node)return true;
            // Import names
            if(p.type==='import_declaration'||p.type==='scoped_identifier'&&
               p.parent&&p.parent.type==='import_declaration')return true;
            // Package names
            if(p.type==='package_declaration'||p.type==='scoped_identifier'&&
               p.parent&&p.parent.type==='package_declaration')return true;
            // Annotation names
            if(p.type==='marker_annotation'||p.type==='annotation')return true;
            // Formal parameter type (not name)
            if(p.type==='formal_parameter'&&p.childForFieldName('type')===node)return true;
            // Pattern variable bindings in instanceof
            if(p.type==='instanceof_expression'&&node!==p.childForFieldName('left'))return true;
            // Record pattern deconstruction variables: case Point(int x, int y)
            if(p.type==='record_pattern'||p.type==='deconstruction_pattern')return true;
            // Unnamed pattern _
            if(node.text==='_')return true;
            return false;
        }

        function walkJavaCalls(node){
            // type_identifier nodes are type references, not calls
            if(node.type==='type_identifier')return;

            if(node.type==='identifier'&&fnSet.has(node.text)&&!isJavaDefName(node)){
                calls[node.text]++;
            }
            // object_creation_expression — new ClassName(...)
            if(node.type==='object_creation_expression'){
                var typeName=node.childForFieldName('type');
                if(typeName&&typeName.type==='type_identifier'&&fnSet.has(typeName.text)){
                    calls[typeName.text]++;
                }
            }
            for(var i=0;i<node.childCount;i++){
                walkJavaCalls(node.child(i));
            }
        }

        walkJavaCalls(root);
        tree.delete();

        // Cache for potential re-use
        Parser._javaCallCache[definingFile]=Object.assign({},calls);
        return calls;
    }catch(e){
        // Fall through to generic regex fallback
    }
}
```

- [ ] **Step 3: Verify call detection works**

Analyze a Java repo in the browser. Click on nodes in the graph — dependency edges should appear between files that call each other's functions. The right panel should show callers for each function.

---

### Task 4: Java layer detection (`detectLayer()`)

**Files:**
- Modify: `index.html:475-503` (`Parser.detectLayer()`)

**Why:** Java projects (especially Spring Boot) have well-defined architectural layers. Path-based + annotation-based detection ensures files are correctly colored in the Layer visualization mode.

- [ ] **Step 1: Add Java-specific path patterns**

In `detectLayer()` at line 475, add new patterns. Insert after the existing `if(l.includes('/config')...` block (around line 496) and before `return'utils';`:

```javascript
// Java-specific paths
if(l.includes('/repository/')||l.includes('/repositories/'))return'data';
if(l.includes('/dao/')||l.includes('/daos/'))return'data';
if(l.includes('/entity/')||l.includes('/entities/'))return'data';
if(l.includes('/dto/')||l.includes('/dtos/'))return'data';
if(l.includes('/domain/'))return'data';
if(l.includes('/mapper/')||l.includes('/mappers/'))return'data';
if(l.includes('/persistence/')||l.includes('/jpa/')||l.includes('/hibernate/')||l.includes('/jdbc/'))return'data';
if(l.includes('/mybatis/'))return'data';
if(l.includes('/flyway/')||l.includes('/liquibase/'))return'data';
if(l.includes('/projection/')||l.includes('/projections/'))return'data';
if(l.includes('/specification/')||l.includes('/specifications/'))return'data';
if(l.includes('/converter/')||l.includes('/converters/'))return'data';
if(l.includes('/exception/')||l.includes('/advice/'))return'utils';
if(l.includes('src/test/java')||l.includes('src/test/'))return'test';
if(l.includes('src/main/resources'))return'config';
// Note: /migration/ is already handled by existing code at line 491
// /resource/ and /resources/ with conditional logic:
if(l.includes('/resource')){if(l.includes('/api/')||l.includes('/rest/'))return'services';return'config';}
```

- [ ] **Step 2: Add annotation-based layer detection for Java**

Create a new method on the Parser object (after `detectLayer`). Add:

```javascript
detectLayerJava:function(p,content){
    if(!content||!p.toLowerCase().endsWith('.java'))return null;
    // Annotation-based detection takes precedence (checked in order)
    if(content.match(/@RestController\b/)||content.match(/@Controller\b/))return'services';
    if(content.match(/@Service\b/)||content.match(/@Component\b/))return'services';
    if(content.match(/@Repository\b/))return'data';
    if(content.match(/@Configuration\b/))return'config';
    if(content.match(/@Entity\b/))return'data';
    if(content.match(/@Mapper\b/))return'data';
    return null;
},
```

- [ ] **Step 3: Wire annotation-based detection into the analysis pipeline**

In both `finishAnalysis()` copies, there are THREE calls to `Parser.detectLayer()` each:

**GitHub copy:**
- Line 2448: code files (inside `if(isCodeFile)` → `Promise.all([...]).then(...)`) — **replace this one**
- Line 2456: non-code files — leave as-is (non-code files won't have Java annotations)
- Line 2461: error fallback — leave as-is (no content available)

**Local copy:**
- Line ~2720: code files — **replace this one**
- Line ~2728: non-code files — leave as-is
- Line ~2734: error fallback — leave as-is

For the TWO code-file call sites, replace:
```javascript
var layer=Parser.detectLayer(f.path);
```
With:
```javascript
var layer=Parser.detectLayerJava(f.path,content)||Parser.detectLayer(f.path);
```

This gives annotation-based detection precedence over path-based, only for code files where `content` is available.

- [ ] **Step 4: Verify layer detection**

Analyze a Spring Boot repo. Switch to Layer view mode. Controllers should be blue (services), repositories should be orange (data), config classes should be pink (config).

---

### Task 5: Java security scanning (`detectSecurity()`)

**Files:**
- Modify: `index.html:845-948` (`Parser.detectSecurity()`)

**Why:** Java has its own class of vulnerabilities (deserialization, JNDI, XXE, JDBC injection, etc.) that the generic scanner doesn't catch. These rules are regex-based and work independently of tree-sitter.

- [ ] **Step 1: Add Java security checks**

After the Python-specific block (line 945, after the closing `}` of the `if(isPyFile&&f.content)` block), add:

```javascript
// Java-specific security checks
var isJavaFile=f.name.endsWith('.java');
if(isJavaFile&&f.content){
    // S1: Unsafe Deserialization
    if(f.content.match(/ObjectInputStream/)&&(f.content.match(/readObject\s*\(/)||f.content.match(/readUnshared\s*\(/))){
        var dLine=lines.findIndex(function(l){return l.match(/readObject\s*\(/)||l.match(/readUnshared\s*\(/);});
        issues.push({severity:'high',title:'Unsafe Deserialization',file:f.name,path:f.path,line:dLine>=0?dLine+1:undefined,desc:'ObjectInputStream.readObject() can execute arbitrary code from untrusted data. Use a safe deserialization library or input validation.',code:dLine>=0?lines[dLine].trim().substring(0,80):''});
    }
    // S2: JNDI Injection
    if(f.content.match(/InitialContext\s*\(/)&&f.content.match(/\.lookup\s*\(/)){
        issues.push({severity:'high',title:'JNDI Injection Risk',file:f.name,path:f.path,desc:'InitialContext.lookup() with user input can lead to remote code execution (Log4Shell-style). Validate and sanitize lookup names.',code:''});
    }
    // S3: XXE
    if((f.content.match(/DocumentBuilderFactory/)||f.content.match(/SAXParserFactory/)||f.content.match(/XMLInputFactory/))&&
       !f.content.match(/DISALLOW_DOCTYPE_DECL/)&&!f.content.match(/EXTERNAL_GENERAL_ENTITIES/)){
        issues.push({severity:'high',title:'XXE Vulnerability',file:f.name,path:f.path,desc:'XML parser without external entity protection. Set DISALLOW_DOCTYPE_DECL or disable EXTERNAL_GENERAL_ENTITIES.',code:''});
    }
    // S4: SQL Injection (JDBC)
    var sqlLines=lines.filter(function(l){return l.match(/Statement\.(execute|executeQuery|executeUpdate)\s*\(/)&&l.includes('+');});
    if(sqlLines.length){
        issues.push({severity:'high',title:'SQL Injection (JDBC)',file:f.name,path:f.path,desc:'String concatenation in Statement.execute(). Use PreparedStatement with parameterized queries.',code:sqlLines[0].trim().substring(0,80)});
    }
    // S5: Command Injection
    if((f.content.match(/Runtime\.getRuntime\(\)\.exec\s*\(/)||f.content.match(/new\s+ProcessBuilder\s*\(/))&&f.content.match(/\+\s*[a-zA-Z]/)){
        issues.push({severity:'high',title:'Command Injection Risk',file:f.name,path:f.path,desc:'Runtime.exec() or ProcessBuilder with string concatenation. Validate and sanitize all command arguments.',code:''});
    }
    // S6: Path Traversal
    var pathLines=lines.filter(function(l){return(l.match(/new\s+File\s*\(/)||l.match(/Paths\.get\s*\(/))&&l.includes('+');});
    if(pathLines.length){
        issues.push({severity:'high',title:'Path Traversal Risk',file:f.name,path:f.path,desc:'File path constructed with string concatenation. Validate paths and use canonicalization.',code:pathLines[0].trim().substring(0,80)});
    }
    // S7: Native Query Injection
    var queryLines=lines.filter(function(l){return l.match(/@Query/)&&l.includes('+');});
    if(queryLines.length){
        issues.push({severity:'high',title:'Native Query Injection',file:f.name,path:f.path,desc:'@Query with string concatenation. Use :param or ?1 parameterized queries instead.',code:queryLines[0].trim().substring(0,80)});
    }
    // S8: SSRF
    var ssrfLines=lines.filter(function(l){return(l.match(/new\s+URL\s*\(/)||l.match(/RestTemplate/)||l.match(/WebClient/))&&l.includes('+');});
    if(ssrfLines.length){
        issues.push({severity:'high',title:'SSRF Risk',file:f.name,path:f.path,desc:'URL constructed with string concatenation. Validate and whitelist target URLs.',code:ssrfLines[0].trim().substring(0,80)});
    }
    // S9: Insecure Random
    if(f.content.match(/new\s+Random\s*\(/)&&!f.content.match(/SecureRandom/)&&!f.path.includes('test')&&!f.path.includes('Test')){
        issues.push({severity:'medium',title:'Insecure Random',file:f.name,path:f.path,desc:'java.util.Random is predictable. Use SecureRandom for security-sensitive operations.',code:''});
    }
    // S10: Weak Cryptography
    if(f.content.match(/["'](DES|DESede|MD5|SHA-1|ECB|Blowfish)["']/)){
        var weakLine=lines.findIndex(function(l){return l.match(/["'](DES|DESede|MD5|SHA-1|ECB|Blowfish)["']/);});
        issues.push({severity:'medium',title:'Weak Cryptography',file:f.name,path:f.path,line:weakLine>=0?weakLine+1:undefined,desc:'Weak crypto algorithm detected. Use AES-256, SHA-256+ or bcrypt instead.',code:weakLine>=0?lines[weakLine].trim().substring(0,80):''});
    }
    // S11: Insecure SSL
    if(f.content.match(/TrustAllCertificates/)||f.content.match(/ALLOW_ALL_HOSTNAME_VERIFIER/)||f.content.match(/setHostnameVerifier/)){
        issues.push({severity:'medium',title:'Insecure SSL Configuration',file:f.name,path:f.path,desc:'SSL certificate validation is disabled or weakened. This enables man-in-the-middle attacks.',code:''});
    }
    // S12: Open CORS
    if(f.content.match(/@CrossOrigin\s*\(\s*["']\*["']\s*\)/)||f.content.match(/allowedOrigins\s*\(\s*["']\*["']\s*\)/)||f.content.match(/allowedOriginPatterns\s*\(\s*["']\*["']\s*\)/)){
        issues.push({severity:'medium',title:'Open CORS Policy',file:f.name,path:f.path,desc:'CORS allows all origins. Restrict to specific trusted domains.',code:''});
    }
    // S13: Log Injection
    var logLines=lines.filter(function(l){return l.match(/log(ger)?\.(info|warn|error|debug)\s*\(/)&&l.includes('+');});
    if(logLines.length>2){
        issues.push({severity:'medium',title:'Log Injection Risk',file:f.name,path:f.path,desc:logLines.length+' log statements use string concatenation. Use parameterized logging with {} placeholders.',code:logLines[0].trim().substring(0,80)});
    }
    // S14: Insecure Cookie
    if(f.content.match(/setSecure\s*\(\s*false\s*\)/)){
        issues.push({severity:'medium',title:'Insecure Cookie',file:f.name,path:f.path,desc:'Cookie secure flag is disabled. Set setSecure(true) and setHttpOnly(true).',code:''});
    }
    // S15: Reflection with User Input
    if(f.content.match(/Class\.forName\s*\(/)&&f.content.match(/\+\s*[a-zA-Z]/)){
        issues.push({severity:'medium',title:'Reflection with User Input',file:f.name,path:f.path,desc:'Class.forName() with dynamic input can load arbitrary classes. Validate class names against an allowlist.',code:''});
    }
    // S16: System.out in Production
    if(!f.path.includes('test')&&!f.path.includes('Test')){
        var sysOutCount=(f.content.match(/System\.(out|err)\.print(ln)?\s*\(/g)||[]).length;
        var stackTraceCount=(f.content.match(/\.printStackTrace\s*\(/g)||[]).length;
        var debugCount=sysOutCount+stackTraceCount;
        if(debugCount>3){
            issues.push({severity:'low',title:'Debug Statements',file:f.name,path:f.path,desc:debugCount+' System.out/printStackTrace calls found. Use a logging framework (SLF4J/Log4j) instead.',code:''});
        }
    }
    // S17: Empty Catch Block
    var emptyCatchCount=(f.content.match(/catch\s*\([^)]+\)\s*\{\s*\}/g)||[]).length;
    if(emptyCatchCount>1){
        issues.push({severity:'low',title:'Empty Catch Blocks',file:f.name,path:f.path,desc:emptyCatchCount+' empty catch blocks found. At minimum, log the exception.',code:''});
    }
}
```

- [ ] **Step 2: Verify security scanning**

Analyze a Java repo that has some of these patterns. Check the Security tab in the right panel — Java-specific issues should appear with correct severity levels.

---

### Task 6: Java pattern detection (`detectPatterns()`)

**Files:**
- Modify: `index.html:504-548` (`Parser.detectPatterns()`)

**Why:** Detecting Java design patterns (Builder, DI, Spring annotations, JPA, Android) helps developers understand the architecture of unfamiliar Java codebases.

- [ ] **Step 1: Add Java pattern detection**

At the end of `detectPatterns()`, before the `return patterns;` statement, add:

```javascript
// Java-specific patterns
var javaFiles=files.filter(function(f){return f.name&&f.name.endsWith('.java')&&f.content;});
if(javaFiles.length>0){
    // Builder pattern
    var builders=javaFiles.filter(function(f){return f.content.match(/class\s+\w*Builder\b/)||
        (f.content.match(/\.build\s*\(\s*\)/)&&f.content.match(/return\s+this\s*;/));});
    if(builders.length)patterns.push({name:'Builder',icon:'🔨',desc:'Constructs complex objects step by step. Common for immutable objects with many parameters.',severity:'info',files:builders.map(function(f){return{name:f.name,path:f.path};}),metrics:{builders:builders.length}});

    // Factory Method
    var factoryMethods=javaFiles.filter(function(f){return f.content.match(/static\s+\w+\s+(create|of|valueOf|newInstance|getInstance)\s*\(/);});
    if(factoryMethods.length)patterns.push({name:'Factory Method',icon:'🏭',desc:'Creates objects via static methods instead of constructors. Enables flexible instantiation.',severity:'info',files:factoryMethods.map(function(f){return{name:f.name,path:f.path};}),metrics:{factories:factoryMethods.length}});

    // Dependency Injection
    var diFiles=javaFiles.filter(function(f){return f.content.match(/@(Autowired|Inject|Value)\b/);});
    if(diFiles.length)patterns.push({name:'Dependency Injection',icon:'💉',desc:'Dependencies are injected by framework instead of created directly. Enables loose coupling and testability.',severity:'info',files:diFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{injections:diFiles.length}});

    // Spring Controller
    var controllers=javaFiles.filter(function(f){return f.content.match(/@(RestController|Controller)\b/);});
    if(controllers.length)patterns.push({name:'Spring Controller',icon:'🌐',desc:'HTTP request handlers. Maps URLs to methods for REST API or web endpoints.',severity:'info',files:controllers.map(function(f){return{name:f.name,path:f.path};}),metrics:{controllers:controllers.length}});

    // Spring Service Layer
    var services=javaFiles.filter(function(f){return f.content.match(/@(Service|Component)\b/)&&!f.content.match(/@(Controller|RestController)\b/);});
    if(services.length)patterns.push({name:'Spring Service',icon:'⚙️',desc:'Business logic layer managed by Spring container.',severity:'info',files:services.map(function(f){return{name:f.name,path:f.path};}),metrics:{services:services.length}});

    // Spring Data Repository
    var repos=javaFiles.filter(function(f){return f.content.match(/extends\s+(JpaRepository|CrudRepository|PagingAndSortingRepository|ReactiveCrudRepository)\b/)||f.content.match(/@Repository\b/);});
    if(repos.length)patterns.push({name:'Spring Data Repository',icon:'🗄️',desc:'Data access layer with automatic query generation from method names.',severity:'info',files:repos.map(function(f){return{name:f.name,path:f.path};}),metrics:{repositories:repos.length}});

    // JPA Entity
    var entities=javaFiles.filter(function(f){return f.content.match(/@Entity\b/)&&f.content.match(/@(Table|Id|Column)\b/);});
    if(entities.length)patterns.push({name:'JPA Entity',icon:'📦',desc:'Database table mapping. Objects are persisted and loaded via JPA/Hibernate.',severity:'info',files:entities.map(function(f){return{name:f.name,path:f.path};}),metrics:{entities:entities.length}});

    // Observer/Event
    var observers=javaFiles.filter(function(f){return f.content.match(/@EventListener\b/)||f.content.match(/@KafkaListener\b/)||f.content.match(/implements\s+\w*Listener\b/)||f.content.match(/ApplicationListener/);});
    if(observers.length)patterns.push({name:'Observer/Event',icon:'📡',desc:'Event-driven communication between components. Decouples publishers from subscribers.',severity:'info',files:observers.map(function(f){return{name:f.name,path:f.path};}),metrics:{listeners:observers.length}});

    // Immutable/Value Object (records)
    var records=javaFiles.filter(function(f){return f.content.match(/\brecord\s+\w+\s*\(/);});
    if(records.length)patterns.push({name:'Immutable Record',icon:'🔒',desc:'Java records — immutable data carriers with auto-generated equals/hashCode/toString.',severity:'info',files:records.map(function(f){return{name:f.name,path:f.path};}),metrics:{records:records.length}});

    // Transaction Management
    var txFiles=javaFiles.filter(function(f){return f.content.match(/@Transactional\b/);});
    if(txFiles.length)patterns.push({name:'Transaction Management',icon:'🔄',desc:'Database transactions managed declaratively via @Transactional.',severity:'info',files:txFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{transactional:txFiles.length}});

    // DAO Pattern
    var daoFiles=javaFiles.filter(function(f){return(f.name.match(/Dao\.java$/i)||f.name.match(/DAO\.java$/))&&
        (f.content.match(/\b(find|save|delete|update|get)\w*\s*\(/));});
    if(daoFiles.length)patterns.push({name:'DAO Pattern',icon:'🗃️',desc:'Data Access Object pattern for database abstraction.',severity:'info',files:daoFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{daos:daoFiles.length}});

    // MyBatis Mapper
    var mybatisFiles=javaFiles.filter(function(f){return f.content.match(/@Mapper\b/)||
        (f.content.match(/@(Select|Insert|Update|Delete)\s*\(/)&&!f.content.match(/@(Database|Dao)\b/));});
    if(mybatisFiles.length)patterns.push({name:'MyBatis Mapper',icon:'🗺️',desc:'MyBatis SQL mapper interface with annotated queries.',severity:'info',files:mybatisFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{mappers:mybatisFiles.length}});

    // JDBC Template
    var jdbcFiles=javaFiles.filter(function(f){return f.content.match(/JdbcTemplate\b/)||f.content.match(/NamedParameterJdbcTemplate\b/);});
    if(jdbcFiles.length)patterns.push({name:'JDBC Template',icon:'🔗',desc:'Spring JDBC Template for simplified database access with SQL queries.',severity:'info',files:jdbcFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{files:jdbcFiles.length}});

    // Module System
    var moduleFiles=javaFiles.filter(function(f){return f.name==='module-info.java';});
    if(moduleFiles.length)patterns.push({name:'Java Module System',icon:'📦',desc:'Java Platform Module System (JPMS) for strong encapsulation and explicit dependencies.',severity:'info',files:moduleFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{modules:moduleFiles.length}});

    // Android: Activity/Fragment
    var androidUI=javaFiles.filter(function(f){return f.content.match(/extends\s+(Activity|AppCompatActivity|Fragment|FragmentActivity)\b/);});
    if(androidUI.length)patterns.push({name:'Android Activity/Fragment',icon:'📱',desc:'Android UI components with lifecycle management.',severity:'info',files:androidUI.map(function(f){return{name:f.name,path:f.path};}),metrics:{components:androidUI.length}});

    // Android: ViewModel
    var viewModels=javaFiles.filter(function(f){return f.content.match(/extends\s+(ViewModel|AndroidViewModel)\b/);});
    if(viewModels.length)patterns.push({name:'Android ViewModel (MVVM)',icon:'🏗️',desc:'MVVM architecture with lifecycle-aware ViewModels.',severity:'info',files:viewModels.map(function(f){return{name:f.name,path:f.path};}),metrics:{viewModels:viewModels.length}});

    // Android: Room Database
    var roomFiles=javaFiles.filter(function(f){return f.content.match(/@(Database|Dao)\b/)&&f.content.match(/@(Query|Insert|Update|Delete)\b/);});
    if(roomFiles.length)patterns.push({name:'Room Database',icon:'💾',desc:'Android Room persistence library for SQLite with compile-time query verification.',severity:'info',files:roomFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{roomFiles:roomFiles.length}});

    // Android: Retrofit
    var retrofitFiles=javaFiles.filter(function(f){return f.content.match(/@(GET|POST|PUT|DELETE|PATCH|HTTP)\s*\(/);});
    if(retrofitFiles.length)patterns.push({name:'Retrofit Service',icon:'🔌',desc:'Type-safe HTTP client for Android/Java using annotated interfaces.',severity:'info',files:retrofitFiles.map(function(f){return{name:f.name,path:f.path};}),metrics:{services:retrofitFiles.length}});

    // Anti: N+1 Query Risk
    var n1Files=javaFiles.filter(function(f){return(f.content.match(/FetchType\.EAGER/g)||[]).length>=3;});
    if(n1Files.length)patterns.push({name:'N+1 Query Risk',icon:'⚠️',desc:'Multiple EAGER fetch types detected. This can cause excessive database queries. Consider using LAZY fetch with JOIN FETCH.',severity:'warning',files:n1Files.map(function(f){return{name:f.name,path:f.path};}),metrics:{files:n1Files.length}});

    // Anti: Utility Class
    var utilAnti=javaFiles.filter(function(f){
        var staticMethods=(f.content.match(/static\s+\w+\s+\w+\s*\(/g)||[]).length;
        var nonStaticMethods=(f.content.match(/(?:public|private|protected)\s+(?!static)\w+\s+\w+\s*\(/g)||[]).length;
        return staticMethods>3&&nonStaticMethods===0&&!f.content.match(/private\s+\w+\s*\(\s*\)/);
    });
    if(utilAnti.length)patterns.push({name:'Utility Class Anti-pattern',icon:'⚠️',desc:'Classes with only static methods and no private constructor. Consider using dependency injection or adding a private constructor.',severity:'warning',files:utilAnti.map(function(f){return{name:f.name,path:f.path};}),metrics:{files:utilAnti.length}});

    // Anti: Excessive Inheritance
    var extendsMap={};
    javaFiles.forEach(function(f){
        var m=f.content.match(/class\s+(\w+)\s+extends\s+(\w+)/);
        if(m)extendsMap[m[1]]=m[2];
    });
    var deepInheritance=[];
    Object.keys(extendsMap).forEach(function(cls){
        var chain=[cls];var cur=cls;
        while(extendsMap[cur]){cur=extendsMap[cur];chain.push(cur);if(chain.length>10)break;}
        if(chain.length>3)deepInheritance.push({name:chain.join(' → '),depth:chain.length});
    });
    if(deepInheritance.length)patterns.push({name:'Excessive Inheritance',icon:'⚠️',desc:'Inheritance chains deeper than 3 levels. Favor composition over inheritance.',severity:'warning',files:deepInheritance.map(function(d){return{name:d.name,path:''};}),metrics:{chains:deepInheritance.length}});
}
```

- [ ] **Step 2: Modify God Class detection for Java**

Find the existing God Object check (line ~2566 for GitHub, ~2827 for local):
```javascript
var godFiles=analyzed.filter(function(f){return f.functions.length>15;});
```

Replace with:
```javascript
var godFiles=analyzed.filter(function(f){
    var isJavaFile=f.name&&f.name.endsWith('.java');
    var fnThreshold=isJavaFile?20:15;
    // Java God Class: 20+ methods OR 500+ lines
    if(isJavaFile)return f.functions.length>fnThreshold||f.lines>500;
    return f.functions.length>fnThreshold;
});
```

Apply the same change in both `finishAnalysis()` copies.

- [ ] **Step 3: Verify pattern detection**

Analyze a Spring Boot repo (e.g., `spring-projects/spring-petclinic`). Check the Patterns tab — Spring Controller, Service, Repository, JPA Entity, DI patterns should appear.

---

### Task 7: Java dead code filtering

**Files:**
- Modify: `index.html:2534-2563` (GitHub `deadFns` filter)
- Modify: `index.html:2801-2825` (local `deadFns` filter)

**Why:** Without Java-aware filtering, almost every method in a Spring/Android project would be flagged as "unused" because they're called by frameworks via reflection/annotations, not by user code.

- [ ] **Step 1: Add Java dead code skip rules to both `deadFns` filters**

In both copies of the `deadFns` filter, after the JS/TS exported function skip (line ~2559 and ~2821), add the following Java rules before `return true;`:

```javascript
// Java-aware: skip annotated methods (framework-managed, same as Python decorators check above)
// The decorators check at the top already handles this for Java since annotations
// are stored in the decorators field. But add Java-specific type/name rules:

// Java: skip constructors, static initializers, compact constructors
if(stats.type==='constructor'||stats.type==='compact_constructor'||stats.type==='static_initializer')return false;
// Java: skip type declarations (classes, interfaces, enums, records, annotations, modules)
if(['class','interface','enum','record','annotation_type','module','abstract_class'].indexOf(stats.type)>=0)return false;
// Java: skip default methods in interfaces
if(stats.type==='default_method')return false;
// Java: skip JVM/Object contract methods
var javaContracts=['equals','hashCode','toString','compareTo','compare','clone','finalize',
    'readObject','writeObject','readResolve','writeReplace'];
if(stats.file&&stats.file.endsWith('.java')&&javaContracts.indexOf(baseName)>=0)return false;
// Java: skip Android lifecycle methods
var androidLifecycle=['onCreate','onStart','onResume','onPause','onStop','onDestroy',
    'onCreateView','onViewCreated','onActivityResult','onRequestPermissionsResult','onReceive','onBind'];
if(stats.file&&stats.file.endsWith('.java')&&androidLifecycle.indexOf(baseName)>=0)return false;
// Java: skip main methods (any signature)
if(stats.file&&stats.file.endsWith('.java')&&baseName==='main')return false;
// Java: skip public methods in public classes (API contract)
if(stats.file&&stats.file.endsWith('.java')&&stats.isExported)return false;
// Java: skip methods in test files
if(stats.file&&(stats.file.endsWith('Test.java')||stats.file.endsWith('Tests.java')||stats.file.endsWith('Spec.java')||stats.file.includes('src/test/')))return false;
```

- [ ] **Step 2: Verify dead code filtering**

Analyze a Spring Boot or Android project. Check the Issues panel — there should NOT be false positives for `@Override` methods, `@Bean` methods, `main()`, constructors, etc. The "Unused Functions" count should be reasonable.

---

### Task 8: Java syntax highlighting (`highlightSyntax()`)

**Files:**
- Modify: `index.html:2947-2991` (`highlightSyntax()`)

**Why:** Better readability in the file preview modal with Java-specific keyword highlighting and `@Annotation` coloring.

- [ ] **Step 1: Separate `isJava` from the grouped languages**

At line 2952, replace:
```javascript
var isJava=['java','kt','scala','cs','go'].includes(ext);
```

With:
```javascript
var isJava=ext==='java';
var isCLike=['kt','kts','scala','cs','go'].includes(ext);
```

- [ ] **Step 2: Update all references to the old `isJava`**

At line 2964 (comment highlighting), change:
```javascript
if(isJS||isJava||isPHP||isCSS)
```
To:
```javascript
if(isJS||isJava||isCLike||isPHP||isCSS)
```

At line 2987 (type annotations), change:
```javascript
if(isJS||isJava)
```
To:
```javascript
if(isJS||isJava||isCLike)
```

- [ ] **Step 3: Add `isCLike` keyword highlighting**

After the existing `isJava` keyword line (line 2978), add a line for `isCLike` that uses the OLD keyword list:
```javascript
if(isCLike)escaped=escaped.replace(/\b(public|private|protected|static|final|void|class|interface|extends|implements|return|if|else|for|while|do|switch|case|break|continue|try|catch|finally|throw|new|import|package|this|super|null|true|false)\b/g,'<span class="syn-kw">$1</span>');
```

- [ ] **Step 4: Replace Java keyword list with expanded version**

Replace the `isJava` keyword regex at line 2978 with:
```javascript
if(isJava){
    escaped=escaped.replace(/\b(public|private|protected|static|final|abstract|synchronized|volatile|transient|native|strictfp|void|class|interface|enum|record|sealed|permits|extends|implements|return|if|else|for|while|do|switch|case|break|continue|try|catch|finally|throw|throws|new|import|package|this|super|null|true|false|default|instanceof|var|yield|assert|module|exports|requires|provides|opens|uses|to|with|when)\b/g,'<span class="syn-kw">$1</span>');
    // non-sealed is hyphenated so \b won't match it — handle separately
    escaped=escaped.replace(/\bnon-sealed\b/g,'<span class="syn-kw">non-sealed</span>');
    escaped=escaped.replace(/(@\w+)/g,'<span class="syn-fn">$1</span>');
}
```

- [ ] **Step 5: Verify syntax highlighting**

Analyze a Java repo. Click on a Java file to open the preview. Keywords should be highlighted. `@Annotations` should appear in the function color (cyan). Java-specific keywords like `sealed`, `record`, `permits`, `var` should be highlighted.

---

### Task 9: Final integration testing

**Files:** None (testing only)

**Why:** End-to-end verification that all 8 tasks work together correctly.

- [ ] **Step 1: Test with Spring Boot repo**

Analyze `spring-projects/spring-petclinic` (or another Spring Boot app). Verify:
- Classes, interfaces, methods extracted in sidebar
- Dependency graph shows connections between controllers → services → repositories
- Security tab shows relevant findings
- Patterns tab shows: Spring Controller, Service, Repository, JPA Entity, DI
- Layer view colors files correctly
- Dead code is not over-reported
- File preview has correct syntax highlighting with annotations

- [ ] **Step 2: Test with plain Java repo**

Analyze `iluwatar/java-design-patterns` (or a similar repo). Verify:
- Singleton, Factory, Builder patterns detected
- Classes and methods extracted correctly
- No tree-sitter errors in console

- [ ] **Step 3: Test with a non-Java repo (regression)**

Analyze a Python or JavaScript repo that worked before. Verify nothing is broken — Python tree-sitter, JS/TS Babel+Acorn, and generic regex extraction all still work correctly.

- [ ] **Step 4: Test fallback (no tree-sitter)**

Temporarily comment out the `initTreeSitterJava()` call. Analyze a Java repo. It should still work with reduced accuracy (regex fallback). No errors should appear. Uncomment after testing.
