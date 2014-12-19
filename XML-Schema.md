# General schema
```xml
<query id = "..." type = "...">
    <parameters>
        <parameter name = "..." value = "..."/>
        ...
    </parameters>
    <schema>
        <expression type = "...">...</expression>
        ...
        <expression type = "...">...</expression>
    </schema>
    <arguments>
        <query>...</query>
        ...
        <query>...</query>
        <expression type = "...">...</expression>
        ...
        <expression type = "...">...</expression>
    </arguments>
</query>
```
---
# Elements
## 1. Expressions
There are such expressions:
* binary: `+, -, *, /, ^, and, or, in, >, <, <=, >=, ==`
* unary : `not, -`
* `function calls`
* constants
* object attributes
* nest object

that can be structured as tree
>               *
           /     \
        3         +
               /     \
        emp.salary dep.bonus

that equals `3 * (emp.salary + dep.bonus)` and finally is expressed via XML as
```xml
<expression type = "*">
    <expression type = "constant" value = "3"/>
    <expression type = "+">
        <expression type = "attribute" name = "salary" ref = "emp"/>
        <expression type = "attribute" name = "bonus" ref = "dep"/>
    </expression>
</expression>
```
## 2. Schema
Schema structure introduces result object's structure that can be declared as expression list. 
Example:
```xml
<schema>
    <expression type = "attribute" name = "id" ref = "emp"/>
    <expression type = "attribute" name = "name" ref = "dep"/>
    <expression type = "*">
        <expression type = "constant" value = "3"/>
        <expression type = "+">
            <expression type = "attribute" name = "salary" ref = "emp"/>
            <expression type = "attribute" name = "bonus" ref = "dep"/>
        </expression>
    </expression>
</schema>
```
Here we selects `emp.id, dep.name, 3 * (emp.salary + dep.bonus)` from query result.

## 3. Parameters
Parameters are need to configure our query (to specify query algorithm, its constants, external library paths and etc.). Every parameter tag has two attributes: name and value.
```xml
<parameters>
    <parameter name = "algorithm" value = "hash join"/>
    ...
</parameters>
```
---
## 4. Arguments
This tag contains nested query arguments - subqueries and expressions
```xml
<arguments>
    <query type = "filter">...</query>

    <query type = "primary">...</query>
    <expression type = "==">
        <expression type = "attribute" name = "id" ref = "emp"/>
        <expression type = "attribute" name = "id" ref = "dep"/>
    </expression>
</arguments>
```
---
## 5. Query
...
### Types
1. Filter - per object operation
XML template:
```xml
<query id = "..." type="filter">
    
</query>
```
| Type        | description   |
| ------------|---------------|
| filter      |  |
| fusion      | |
| join | |
| aggregation | |
| nest| |
| unnest| |
| group join| |
| Set-theoretical operators| |

---
