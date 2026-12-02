# @trysac/json-schema-forms

Accessible HTML forms generated from a JSON Schema 2020-12 subset, with if/then/else conditional visibility and an integrated validator providing RFC 6901 JSON Pointer error paths.

## The Problem

Teams describe data with JSON Schema and then hand-build forms that drift from it: labels are missing, errors are not linked to fields, conditional fields are guessed, and client validation disagrees with the server. Existing generators often output inaccessible markup or wrap validators they do not control.

## Installation

```bash
git clone https://github.com/Trysac/u910-json-schema-forms.git
cd u910-json-schema-forms
npm install
npm run build
```

## Usage

```typescript
import { compileForm, renderHtml, validate } from "@trysac/json-schema-forms";

const schema = { type: "object", properties: { name: { type: "string", title: "Name", minLength: 1 } }, required: ["name"] };
const form = compileForm(schema);
const errors = validate(form, { name: "" });
const html = renderHtml(form, { value: { name: "" }, errors });
```

## Public API

### `compileForm(schema: object, opts?: CompileOptions): Form`
Compiles a schema. Supports: type (incl. arrays), enum, const, required, properties, additionalProperties (true or false; a schema value is rejected), boolean subschemas (`true` only; `false` is rejected), items, minItems, maxItems, minLength, maxLength (Unicode code points), pattern (max 1,000 chars), minimum, maximum, exclusiveMinimum, exclusiveMaximum, multipleOf, allOf, if/then/else, $ref to '#/$defs/<name>', $defs, title, description, default.
Throws `FormError` for unsupported keywords or invalid structures.

### `validate(form: Form, value: unknown, opts?: ValidateOptions): FieldError[]`
Validates a value. Returns array of `FieldError` { path, code, message }. Errors are sorted by path, then by keyword order (required, type, enum, etc.).

### `renderHtml(form: Form, opts?: RenderOptions): string`
Renders HTML fragments. Assigns IDs like `jsf-n`. Escapes all text/attributes.

### `visibleFields(form: Form, value: unknown): string[]`
Returns active JSON Pointers based on conditional logic.

## Why not react-jsonschema-form?

`@trysac/json-schema-forms` provides framework-free HTML with explicit accessibility rules (WCAG 2.1 AA) and a validator whose subset is explicitly declared and controlled, unlike RJSF which relies on specific framework bindings and a wider, less predictable validation set.

## Security

See [docs/SECURITY.md](docs/SECURITY.md).
