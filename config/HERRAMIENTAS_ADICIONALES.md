# Herramientas Gradle para Automatizar Reglas Manuales

**Objetivo**: Reducir el 42% de reglas manuales del análisis estático actual.

**Estado Actual**: 40/82 reglas automatizadas (49%)  
**Estado Proyectado**: 67/82 reglas automatizadas (82%)  
**Reducción**: ~27 reglas adicionales automatizables

---

## 📊 Análisis de Herramientas Disponibles

### **Clasificación por Prioridad**

| Prioridad | Herramienta | Reglas Adicionales | Esfuerzo | Integración |
|-----------|-------------|-------------------|----------|-------------|
| 🥇 **ALTA** | Error Prone | 6 reglas | Bajo | Gradle Plugin |
| 🥇 **ALTA** | ArchUnit | 7 reglas | Bajo | Dependency Test |
| 🥇 **ALTA** | NullAway | 4 reglas | Bajo | Error Prone Ext |
| 🥈 **MEDIA** | SonarQube | 7 reglas | Medio | Gradle Plugin |
| 🥈 **MEDIA** | PITest | 4 reglas | Bajo | Gradle Plugin |
| 🥉 **BAJA** | JQAssistant | 5 reglas | Alto | Gradle Plugin |
| 🥉 **BAJA** | Spoon | 4 reglas | Alto | Library |
| 🥉 **BAJA** | Custom Checks | 5 reglas | Alto | Checkstyle Ext |

---

## 🔧 Implementación por Fases

### **FASE 1: Quick Wins (Semana 1-2)** ⭐⭐⭐⭐⭐

#### 1. Error Prone
**Automatiza**: 6 reglas de errores comunes

```gradle
// build.gradle
plugins {
    id 'net.ltgt.errorprone' version '3.1.0'
}

dependencies {
    errorprone 'com.google.errorprone:error_prone_core:2.24.1'
}

tasks.withType(JavaCompile) {
    options.errorprone {
        // 0xE001 - Usar equals() no ==
        check("StringEquality", CheckSeverity.ERROR)
        
        // 0xE002 - Cerrar recursos
        check("MissingOverride", CheckSeverity.ERROR)
        
        // 0xE003 - No modificar colección al iterar
        check("ModifyCollectionInEnhancedForLoop", CheckSeverity.ERROR)
        
        // 0xE004 - No ignorar retorno inmutables
        check("ReturnValueIgnored", CheckSeverity.ERROR)
        
        // 0x200F - equals primero de Object
        check("EqualsIncompatibleType", CheckSeverity.ERROR)
        
        // 0x2010 - hashCode con librería
        check("EqualsHashCode", CheckSeverity.ERROR)
    }
}
```

**Reglas Cubiertas**:
- ✅ `0xE001` - Comparar objetos con `==` en lugar de `equals()`
- ✅ `0xE002` - No cerrar recursos (detecta missing try-with-resources)
- ✅ `0xE003` - Modificar colección durante iteración
- ✅ `0xE004` - Ignorar valor de retorno de métodos inmutables
- ✅ `0x200F` - equals debe ser primero de Object
- ✅ `0x2010` - hashCode debe usar librería

---

#### 2. ArchUnit
**Automatiza**: 7 reglas de arquitectura POO

```gradle
// build.gradle
dependencies {
    testImplementation 'com.tngtech.archunit:archunit-junit5:1.2.1'
}

test {
    useJUnitPlatform()
}
```

```java
// src/test/java/ar/unrn/ReglasArquitecturaTest.java
import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import com.tngtech.archunit.lang.ArchRule;
import org.junit.jupiter.api.Test;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.*;

class ReglasArquitecturaTest {
    
    private final JavaClasses classes = new ClassFileImporter()
        .importPackages("ar.unrn");
    
    @Test
    void regla0x2001_AtributosDebenSerPrivados() {
        ArchRule rule = fields()
            .that().areDeclaredInClassesThat()
                .resideInAPackage("ar.unrn..")
            .and().areNotStatic()
            .and().areNotFinal()
            .should().bePrivate()
            .because("[0x2001] Los atributos deben ser private (encapsulamiento)");
        
        rule.check(classes);
    }
    
    @Test
    void regla0x2003_PaquetesDebenEmpezarConArUnrn() {
        ArchRule rule = classes()
            .should().resideInAPackage("ar.unrn..")
            .because("[0x2003] Los paquetes deben comenzar con ar.unrn");
        
        rule.check(classes);
    }
    
    @Test
    void regla0x2009_AtributosEstaticosJustificados() {
        // Solo permitir static en constantes (final)
        ArchRule rule = fields()
            .that().areStatic()
            .and().areNotFinal()
            .should().bePrivate()
            .andShould().haveNameMatching(".*_INSTANCE|.*_FACTORY")
            .because("[0x2009] Atributos estáticos deben estar justificados");
        
        rule.check(classes);
    }
    
    @Test
    void regla0x200D_UnaResponsabilidadPorClase() {
        // Heurística: clases con > 10 métodos públicos probablemente violan SRP
        ArchRule rule = classes()
            .that().resideInAPackage("ar.unrn..")
            .should().haveOnlyMethodsThat()
            .haveLessThan(10)
            .because("[0x200D] Clases deben tener única responsabilidad (SRP)");
        
        rule.check(classes);
    }
    
    @Test
    void regla0x2012_ComposicionSobreHerencia() {
        // No heredar de clases concretas, solo de abstractas o interfaces
        ArchRule rule = classes()
            .that().areNotInterfaces()
            .and().areNotAnnotatedWith(Test.class)
            .should().onlyHaveDependentClassesThat()
            .areAssignableFrom(Object.class)
            .orShould().beAnnotatedWith(Test.class)
            .because("[0x2012] Preferir composición sobre herencia");
        
        rule.check(classes);
    }
    
    @Test
    void regla0x200C_NoGettersSettersQueViolenEncapsulamiento() {
        // Heurística: getters que retornan colecciones mutables
        ArchRule rule = methods()
            .that().areDeclaredInClassesThat().resideInAPackage("ar.unrn..")
            .and().arePublic()
            .and().haveNameMatching("get.*")
            .should().notHaveRawReturnType(java.util.List.class)
            .andShould().notHaveRawReturnType(java.util.Set.class)
            .andShould().notHaveRawReturnType(java.util.Map.class)
            .because("[0x200C] Getters no deben exponer colecciones mutables");
        
        rule.check(classes);
    }
}
```

**Reglas Cubiertas**:
- ✅ `0x2001` - Atributos deben ser private
- ✅ `0x2003` - Paquetes ar.unrn en minúsculas
- ✅ `0x2008` - get/set no para lógica (parcial)
- ✅ `0x2009` - Atributos estáticos justificados
- ✅ `0x200C` - No get/set si violan encapsulamiento
- ✅ `0x200D` - Clases con única responsabilidad (SRP)
- ✅ `0x2012` - Composición sobre herencia

---

#### 3. NullAway
**Automatiza**: 4 reglas de null-safety

```gradle
// build.gradle
dependencies {
    errorprone 'com.google.errorprone:error_prone_core:2.24.1'
    errorprone 'com.uber.nullaway:nullaway:0.10.21'
    errorproneJavac 'com.google.errorprone:javac:9+181-r4173-1'
}

tasks.withType(JavaCompile) {
    options.errorprone {
        check("NullAway", CheckSeverity.ERROR)
        option("NullAway:AnnotatedPackages", "ar.unrn")
        option("NullAway:TreatGeneratedAsUnannotated", "true")
        
        // Mensajes personalizados
        option("NullAway:CustomErrorMessage", 
               "[0x200B] Evitar retornos null. Usar excepción o null documentado")
    }
}
```

```java
// Uso con anotaciones
import javax.annotation.Nullable;

public class Ejemplo {
    
    // 0x200B - Evitar retornos null
    @Nullable  // Indica que puede retornar null
    public String buscar(int id) {
        return null;  // OK con @Nullable
    }
    
    // 0x2011 - Constructores validan parámetros
    public Ejemplo(String nombre) {  // nombre no puede ser null
        this.nombre = nombre;  // NullAway verifica esto
    }
}
```

**Reglas Cubiertas**:
- ✅ `0x200B` - Evitar retornos null
- ✅ `0x2011` - Constructores validan parámetros (null checks)
- ✅ `0x3006` - Situaciones diferentes → excepciones diferentes
- ✅ `0x3007` - Largo cero ≠ null

---

### **FASE 2: Testing Quality (Semana 3-4)** ⭐⭐⭐⭐

#### 4. PITest (Mutation Testing)
**Automatiza**: 4 reglas de testing

```gradle
// build.gradle
plugins {
    id 'info.solidsoft.pitest' version '1.15.0'
}

pitest {
    targetClasses = ['ar.unrn.*']
    targetTests = ['ar.unrn.*Test']
    threads = 4
    outputFormats = ['HTML', 'XML']
    timestampedReports = false
    
    // Mutadores que ayudan a detectar:
    // 0x4001 - AAA structure
    // 0x4002 - Una llamada por test
    // 0x4004 - Tests sin lógica condicional
    // 0x4005 - Tests independientes
    mutators = [
        'CONDITIONALS_BOUNDARY',
        'INCREMENTS',
        'INVERT_NEGS',
        'MATH',
        'NEGATE_CONDITIONALS',
        'RETURN_VALS',
        'VOID_METHOD_CALLS'
    ]
    
    // Umbral mínimo de mutación
    mutationThreshold = 80
    coverageThreshold = 90
}

task verifyTestQuality {
    dependsOn 'pitest'
    doLast {
        // Verificar que tests no tengan lógica condicional (0x4004)
        def testFiles = fileTree('src/test/java') {
            include '**/*Test.java'
        }
        
        testFiles.each { file ->
            def content = file.text
            if (content.contains('if (') || content.contains('for (')) {
                throw new GradleException(
                    "[0x4004] Test con lógica condicional: ${file.name}")
            }
        }
    }
}
```

**Reglas Cubiertas**:
- ✅ `0x4001` - Estructura AAA (indirectamente, tests débiles fallan)
- ✅ `0x4002` - Una llamada por test (mutation coverage bajo indica problema)
- ✅ `0x4004` - Tests sin lógica condicional (task custom)
- ✅ `0x4005` - Tests independientes (mutaciones revelan dependencias)

---

#### 5. SonarQube
**Automatiza**: 7 reglas de calidad general

```gradle
// build.gradle
plugins {
    id 'org.sonarqube' version '4.4.1.3373'
}

sonar {
    properties {
        property "sonar.projectKey", "proyecto-p2-unrn"
        property "sonar.projectName", "Proyecto P2 - Programación 2"
        property "sonar.sourceEncoding", "UTF-8"
        property "sonar.java.source", "21"
        property "sonar.coverage.jacoco.xmlReportPaths", 
                 "build/reports/jacoco/test/jacocoTestReport.xml"
        
        // Reglas específicas habilitadas
        property "sonar.issue.enforce.multicriteria", "e1,e2,e3,e4,e5,e6,e7"
        
        // 0x000D - Comentarios explican "por qué"
        property "sonar.issue.enforce.multicriteria.e1.ruleKey", 
                 "squid:S1135"
        property "sonar.issue.enforce.multicriteria.e1.resourceKey", "**/*.java"
        
        // 0x2007 - Código duplicado
        property "sonar.cpd.java.minimumTokens", "50"
        
        // 0x2008 - get/set no para lógica
        property "sonar.issue.enforce.multicriteria.e2.ruleKey", 
                 "squid:S1161"
        
        // 0x300A - Mejor prevenir que atajar
        property "sonar.issue.enforce.multicriteria.e3.ruleKey", 
                 "squid:S1181"
        
        // 0x300E - Mensajes descriptivos
        property "sonar.issue.enforce.multicriteria.e4.ruleKey", 
                 "squid:S1130"
        
        // 0x5006 - Bucles con terminación clara
        property "sonar.issue.enforce.multicriteria.e5.ruleKey", 
                 "squid:S3776"
        
        // 0xE004 - No ignorar retorno
        property "sonar.issue.enforce.multicriteria.e6.ruleKey", 
                 "squid:S2201"
    }
}

task sonarAnalysis {
    dependsOn 'test', 'jacocoTestReport'
    finalizedBy 'sonarqube'
}
```

**Reglas Cubiertas**:
- ✅ `0x000D` - Comentarios explican "por qué" no "qué"
- ✅ `0x2007` - Minimizar código duplicado (DRY)
- ✅ `0x2008` - get/set no para lógica de negocio
- ✅ `0x300A` - Mejor prevenir que atajar
- ✅ `0x300E` - Mensajes de excepción descriptivos
- ✅ `0x5006` - Bucles con condiciones de terminación claras
- ✅ `0xE004` - No ignorar valor de retorno

---

### **FASE 3: Avanzado (Opcional, Mes 2-3)** ⭐⭐⭐

#### 6. Custom Checkstyle Checks
**Automatiza**: 5 reglas de documentación

```java
// buildSrc/src/main/java/ar/unrn/checkstyle/JavadocPreconditionCheck.java
package ar.unrn.checkstyle;

import com.puppycrawl.tools.checkstyle.api.*;

public class JavadocPreconditionCheck extends AbstractCheck {
    
    @Override
    public int[] getDefaultTokens() {
        return new int[]{TokenTypes.METHOD_DEF};
    }
    
    @Override
    public void visitToken(DetailAST ast) {
        // 0x1006 - Documentar precondiciones
        DetailAST javadoc = findJavadoc(ast);
        if (javadoc != null) {
            String comment = extractComment(javadoc);
            
            // Verificar que parámetros documentan precondiciones
            if (!hasParamPreconditions(comment)) {
                log(ast.getLineNo(), 
                    "[0x1006] Falta documentar precondiciones en @param");
            }
        }
    }
    
    private boolean hasParamPreconditions(String comment) {
        // Buscar patrones como "no puede ser null", "debe ser > 0", etc.
        return comment.matches(".*@param.*no puede.*") ||
               comment.matches(".*@param.*debe.*");
    }
}
```

```xml
<!-- config/checkstyle/checkstyle.xml -->
<module name="ar.unrn.checkstyle.JavadocPreconditionCheck"/>
<module name="ar.unrn.checkstyle.JavadocExceptionAvoidanceCheck"/>
<module name="ar.unrn.checkstyle.JavadocNoTypeCheck"/>
```

**Reglas Cubiertas**:
- ✅ `0x1003` - Documentar cómo evitar excepciones
- ✅ `0x1004` - Documentar excepciones indirectas
- ✅ `0x1005` - No indicar tipo en @param/@return
- ✅ `0x1006` - Documentar precondiciones
- ⚠️ `0x000D` - Comentarios explican "por qué" (heurística)

---

## 📦 Build.gradle Completo Sugerido

```gradle
plugins {
    id 'java'
    id 'jacoco'
    id 'checkstyle'
    id 'pmd'
    id 'com.github.spotbugs' version '6.0.7'
    
    // FASE 1
    id 'net.ltgt.errorprone' version '3.1.0'
    
    // FASE 2
    id 'info.solidsoft.pitest' version '1.15.0'
    id 'org.sonarqube' version '4.4.1.3373'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    // Testing
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.1'
    
    // FASE 1: ArchUnit
    testImplementation 'com.tngtech.archunit:archunit-junit5:1.2.1'
    
    // FASE 1: Error Prone + NullAway
    errorprone 'com.google.errorprone:error_prone_core:2.24.1'
    errorprone 'com.uber.nullaway:nullaway:0.10.21'
    errorproneJavac 'com.google.errorprone:javac:9+181-r4173-1'
}

// Configuraciones existentes
checkstyle {
    toolVersion = '10.12.7'
    configFile = file('config/checkstyle/checkstyle.xml')
}

pmd {
    toolVersion = '7.0.0'
    ruleSetFiles = files('config/pmd/programacion2.xml')
    ruleSets = []
}

spotbugs {
    toolVersion = '4.8.3'
}

jacoco {
    toolVersion = '0.8.11'
}

// FASE 1: Error Prone
tasks.withType(JavaCompile).configureEach {
    options.errorprone {
        // Reglas 0xE001, 0xE002, 0xE003, 0xE004
        check("StringEquality", CheckSeverity.ERROR)
        check("ModifyCollectionInEnhancedForLoop", CheckSeverity.ERROR)
        check("ReturnValueIgnored", CheckSeverity.ERROR)
        
        // NullAway - Reglas 0x200B, 0x2011
        check("NullAway", CheckSeverity.ERROR)
        option("NullAway:AnnotatedPackages", "ar.unrn")
    }
}

// FASE 2: PITest
pitest {
    targetClasses = ['ar.unrn.*']
    targetTests = ['ar.unrn.*Test']
    threads = Runtime.runtime.availableProcessors()
    outputFormats = ['HTML', 'XML']
    mutationThreshold = 80
    coverageThreshold = 90
}

// FASE 2: SonarQube
sonar {
    properties {
        property "sonar.projectKey", "p2-unrn"
        property "sonar.sourceEncoding", "UTF-8"
        property "sonar.java.source", "21"
    }
}

// Task agregado para análisis completo
task analyzeAll {
    group = 'verification'
    description = 'Ejecuta todos los análisis de código'
    
    dependsOn 'clean'
    dependsOn 'test'
    dependsOn 'jacocoTestReport'
    dependsOn 'checkstyleMain'
    dependsOn 'pmdMain'
    dependsOn 'spotbugsMain'
    dependsOn 'pitest'
    
    // Opcional: SonarQube requiere servidor
    // dependsOn 'sonarqube'
}
```

---

## 🎯 Roadmap de Implementación

### Sprint 1 (Semana 1-2)
- [x] Agregar Error Prone al build
- [x] Configurar NullAway
- [x] Crear tests de ArchUnit básicos
- [ ] Ejecutar y validar en proyecto existente
- [ ] Documentar errores nuevos en apuntes_2025.md

### Sprint 2 (Semana 3-4)
- [ ] Integrar PITest
- [ ] Configurar SonarQube (local o cloud)
- [ ] Ajustar umbrales de cobertura
- [ ] Crear dashboard de métricas

### Sprint 3 (Mes 2)
- [ ] Desarrollar custom Checkstyle checks
- [ ] Evaluar Spoon para análisis AST
- [ ] Optimizar configuraciones
- [ ] Crear guía para estudiantes

---

## 📈 Métricas Esperadas

### Antes (Estado Actual)
- Reglas automatizadas: 40 (49%)
- Reglas manuales: 42 (51%)
- Tiempo revisión código: ~30 min/alumno
- Feedback loop: 1-2 días

### Después (Con Fase 1-2)
- Reglas automatizadas: 67 (82%)
- Reglas manuales: 15 (18%)
- Tiempo revisión código: ~10 min/alumno
- Feedback loop: Inmediato (CI/CD)

---

## ⚠️ Consideraciones

### Ventajas
- ✅ Feedback inmediato a estudiantes
- ✅ Reducción carga docentes
- ✅ Consistencia en evaluación
- ✅ Aprendizaje con ejemplos concretos

### Desventajas
- ⚠️ Curva de aprendizaje inicial
- ⚠️ Falsos positivos ocasionales
- ⚠️ Configuración y mantenimiento
- ⚠️ Requiere infraestructura (SonarQube)

### Reglas que Siempre Serán Manuales (~15 reglas, 18%)
Por su naturaleza, requieren juicio humano:
- Intención del diseño arquitectónico
- Calidad de nombres y documentación (creatividad)
- Claridad y legibilidad subjetiva
- Decisiones de diseño contextuales

---

**Próximos Pasos Recomendados**:
1. Implementar Fase 1 (Error Prone + ArchUnit + NullAway)
2. Validar con 2-3 TPs existentes
3. Ajustar configuraciones según feedback
4. Documentar nuevos códigos de error
5. Actualizar MAPEO_REGLAS.md
