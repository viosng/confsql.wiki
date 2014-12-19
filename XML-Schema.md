# General schema
```xml
<query id = "<query id to reference on it's result from parent queries>" name = "...">
    <parameters>
        <parameter name = "..." value = "..."/>
        ...
    </parameters>
    <schema>
        <attribute type = "field|nest_result" ref = "<argument reference>"/>
        ...
    </schema>
    <arguments>
        <query>...</query>
        ...
        <query>...</query>
        <expression type = "...">...</expression>
    </arguments>
</query>
```
# Queries
...
## Types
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

# Schema
...
## Types
| Type        | description   |
| ------------|---------------|
| field | |
| group | |

# Arguments
...
# Expressions
...