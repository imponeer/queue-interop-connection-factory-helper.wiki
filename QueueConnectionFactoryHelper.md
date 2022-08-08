##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!# Imponeer\QueueInteropConnectionFactoryHelper\QueueConnectionFactoryHelper

Queue-Interop factory helper





## Methods

| Name | Description |
|------|-------------|
|[createContext](#queueconnectionfactoryhelpercreatecontext)|Create context from dsn|
|[getFactory](#queueconnectionfactoryhelpergetfactory)|Get connection context based on DSN|




### QueueConnectionFactoryHelper::createContext

**Description**

```php
public static createContext (string $dsn)
```

Create context from dsn



**Parameters**

* `(string) $dsn`
: Connection string

**Return Values**

`\Context`




<hr />


### QueueConnectionFactoryHelper::getFactory

**Description**

```php
public static getFactory (string $dsn)
```

Get connection context based on DSN



**Parameters**

* `(string) $dsn`
: DSN string to make connection

**Return Values**

`\Context`




**Throws Exceptions**


`\DSNNotSupportedException`


`\EmptyDSNException`


<hr />

