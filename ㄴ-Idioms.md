자주쓰는 idioms

### Creating DTOs (POJOs/POCOs)

- DTO: Data Transfer Object
- POJO: Plain Old Java Object
- POCO: Plain Old CLR(Common Language Runtime) Object

```
data class Customer(val name: String, val email: String)
```
다음 함수들과 함께 Customer 클래스 제공

- getters (and setters in case of vars) for all properties
- equals()
- hashCode()
- toString()
- copy()
- component1(), component2(), …, for all properties


