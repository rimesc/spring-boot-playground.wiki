# Notes

## Using the Validation API with Spring Web MVC

### Problem
A situation commonly encountered when designing a CRUD REST API is that different operations require slightly different representations of the same entity.  For example, many of the entity's properties might be required on the request body for creating the entity, but optional when updating an existing entity; the ID may be required on the response to a read request but not allowed on the request body when creating or updating the entity.

One approach is to use different classes (possibly with inheritance or composition relationships) to represent the different request and response bodies.  While this has its benefits, it can result in a proliferation of classes representing the same type of entity in different contexts.

### Solution

Validation annotations — such as `@Null` and `@NotNull` — can be assigned to different groups to control the validation performed in different contexts.  For example, it's possible to create validation groups for creating, reading and updating entities (deleting typically doesn't require a representation of the entity):

```java
interface Create extends Default {}
interface Read extends Default {}
interface Update extends Default {}

record Entity(
  // read-only field
  @NotNull(groups=Read.class)
  @Null(groups={Create.class, Update.class})
  String id,
  // required on creation, optional on update
  @NotNull(groups={Read.class, Update.class})
  String name
) {}
```

To use validation groups with Spring MVC/WebFlux, add the @Validated annotation to each controller method with the relevant group as an argument:

```java
@GetMapping("/{id}")
@Validated(Read.class)
@Valid
@ResponseBody
Entity getEntity(@PathVariable String id) { ... }

@PostMapping("/")
@Validated(Create.class)
@ResponseBody
Entity createEntity(@Valid @RequestBody Entity entity) { ... }

@PutMapping("/{id}")
@Validated(Update.class)
@ResponseBody
Entity updateEntity(@PathVariable String id, @Valid @RequestBody Entity entity) { ... }
```

Commonly-used combinations of constraints can be turned into composites using meta-annotations:

```java
@Target({ METHOD, FIELD, ANNOTATION_TYPE, CONSTRUCTOR, PARAMETER, TYPE_USE })
@Retention(RUNTIME)
@Constraint(validatedBy = { })
@Documented
@Null
@Length(min = 1, max = 256)
public @interface ValidName {

  String message() default "{org.hibernate.validator.constraints.Length.message}";

  Class<?>[] groups() default {};

}
```

The `@Constraint` annotation is required - without it, the annotation won’t be processed.  The `groups` attribute is also required and **must** have a default value of `{}`.

However, you can’t use this to create annotations for commonly-used combinations of validation groups, because the groups have to be set on the meta-annotation itself.