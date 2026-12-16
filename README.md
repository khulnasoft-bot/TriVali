# TriVali

TriVali is a TypeScript-first schema validation library for parsing, transforming, and validating runtime data with static type inference.

<a aria-label="NPM version" href="https://www.npmjs.com/package/trivali"><img alt="npm version" src="https://img.shields.io/npm/v/trivali.svg?style=flat-square&labelColor=000000"></a>
<a aria-label="License" href="https://github.com/khulnasoft-bot/TriVali/blob/master/LICENSE"><img alt="license" src="https://img.shields.io/npm/l/trivali.svg?style=flat-square&labelColor=000000"></a>
<a aria-label="CI status" href="https://github.com/khulnasoft-bot/TriVali/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/khulnasoft-bot/TriVali/ci.yml?branch=master&style=flat-square&labelColor=000000"></a>
<a aria-label="TypeScript" href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-ready-0074c1.svg?style=flat-square&labelColor=000000"></a>

## Features

- Runtime schema validation for objects, strings, numbers, booleans, dates, arrays, tuples, and mixed values
- Parse/coerce input (`cast`, `validate`) or validate without coercion (`strict` mode)
- TypeScript type inference with `InferType<typeof schema>`
- Sync and async validation (`validateSync` / `validate`)
- Custom tests, transforms, refs, and conditional schemas (`when`)
- Standard Schema v1 support (`~standard`) for ecosystem interop
- ESM and CommonJS package exports

## Install

```bash
npm install trivali
# pnpm add trivali
# yarn add trivali
```

## Quick start

```ts
import { object, string, number, date, InferType } from 'trivali';

const userSchema = object({
  name: string().required(),
  age: number().required().positive().integer(),
  email: string().email(),
  website: string().url().nullable(),
  createdOn: date().default(() => new Date()),
});

type User = InferType<typeof userSchema>;

const user = await userSchema.validate({
  name: 'Ada',
  age: '42',
  email: 'ada@example.com',
  website: null,
  createdOn: '2024-01-01T00:00:00.000Z',
});
// user.age === 42
// user.createdOn instanceof Date === true
```

## Table of contents

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
<!-- END doctoc generated TOC please keep comment here to allow auto update -->

- [Usage](#usage)
  - [Parse and validate](#parse-and-validate)
  - [TypeScript](#typescript)
  - [Standard Schema (v1)](#standard-schema-v1)
  - [Custom validation](#custom-validation)
  - [Error handling](#error-handling)
- [Compatibility](#compatibility)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)
- [License](#license)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

- [Usage](#usage)
  - [Parse and validate](#parse-and-validate)
  - [TypeScript](#typescript)
  - [Standard Schema (v1)](#standard-schema-v1)
  - [Custom validation](#custom-validation)
  - [Error handling](#error-handling)
- [Compatibility](#compatibility)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)
- [License](#license)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Usage

### Parse and validate

- `validate(value, options?)` parses (unless `strict: true`) and validates asynchronously. It returns `Promise<InferType<Schema>>` and throws `ValidationError` on failure.
- `validateSync(value, options?)` does the same synchronously (only when your tests are synchronous).
- `isValid(value, options?)` / `isValidSync(value, options?)` return a boolean.
- `cast(value, options?)` transforms/coerces a value without running validation tests.

```ts
import { number, object, string } from 'trivali';

const schema = object({
  name: string().trim().required(),
  age: number().required().integer(),
});

// async validation (returns a Promise)
const parsed = await schema.validate({ name: '  Ada  ', age: '42' });
// parsed => { name: 'Ada', age: 42 }

// sync validation
const parsedSync = schema.validateSync({ name: 'Ada', age: 42 });
// parsedSync => { name: 'Ada', age: 42 }

// strict mode: no coercion/transforms from parsing
await schema.validate({ name: 'Ada', age: '42' }, { strict: true });
// throws ValidationError: age must be a `number` type, but the final value was: `"42"`.

// cast only (no tests)
const coerced = schema.cast({ name: 'Ada', age: '42' });
// coerced => { name: 'Ada', age: 42 }
```

### TypeScript

Use `InferType<typeof schema>` to derive the output type.

```ts
import { object, string, number, InferType } from 'trivali';

const schema = object({
  name: string().required(),
  age: number().default(0),
});

type Data = InferType<typeof schema>;
// { name: string; age: number }
```

Notes:
- Enable `strictNullChecks` in your TypeScript config for accurate inferred types.
- Defaults affect inferred types (a default makes the output defined).

### Standard Schema (v1)

TriVali schemas expose a Standard Schema v1 interface via `~standard`.

```ts
import { object, string } from 'trivali';

const schema = object({ name: string().required() });
const result = await schema['~standard'].validate({ name: 'Ada' });

if (result.issues) {
  // result.issues: Standard Schema issues
} else {
  // result.value: validated output
}
```

The package also exports Standard Schema types (`StandardSchema`, `StandardResult`, `StandardIssue`, etc.).

### Custom validation

```ts
import { string } from 'trivali';

const sku = string().test(
  'is-sku',
  '${path} must start with "sku-"',
  (value) => value == null || value.startsWith('sku-'),
);

await sku.validate('sku-123'); // 'sku-123'
await sku.validate('nope');    // throws ValidationError
```

### Error handling

Failed validation throws `ValidationError`.

```ts
import { object, string, number, ValidationError } from 'trivali';

const schema = object({
  name: string().required(),
  age: number().required().integer(),
});

try {
  await schema.validate({ age: 1.2 }, { abortEarly: false });
} catch (err) {
  if (err instanceof ValidationError) {
    err.name;   // 'ValidationError'
    err.errors; // ['name is a required field', 'age must be an integer']
    err.inner;  // ValidationError[] (one per failing field)
    err.path;   // undefined at the root
    err.value;  // the original input value
  }
}
```

Useful options for `validate` / `validateSync`:
- `strict: boolean` — skip coercion/transforms.
- `abortEarly: boolean` — default `true`; set `false` to collect all errors.
- `stripUnknown: boolean` — remove unknown object keys.
- `recursive: boolean` — validate nested schemas (default `true`).
- `context: object` — value used by `$` refs/conditions.

## Compatibility

- Node.js: 20+ (CI tests Node 20 and 22).
- Module formats: ESM (`import`) and CommonJS (`require`), via package `exports`.
- TypeScript: works with TypeScript projects; enable `strictNullChecks` for correct inference.

## Troubleshooting

- **`validate(...)` returns a Promise**: use `await schema.validate(value)` or `schema.validateSync(value)`.
- **Value was not coerced**: pass `{ strict: false }` (default) or call `cast()`; in strict mode values must already match the target type.
- **Unexpected `undefined` in inferred types**: add `.required()` / `.default(...)` / `.nullable()` to express intent.
- **Getting all errors**: use `{ abortEarly: false }` and inspect `err.inner`.
- **TypeScript import/type issues**: ensure your resolver supports `package.json#exports` (NodeNext/Bundler module resolution) and that `strictNullChecks` is enabled.

## API reference

This package exports schema builders (`mixed`, `string`, `number`, `boolean`/`bool`, `date`, `array`, `object`, `tuple`, `ref`, `lazy`), helpers (`reach`, `getIn`, `addMethod`, `setLocale`, `isSchema`, `printValue`), classes (`Schema`, `MixedSchema`, `StringSchema`, `NumberSchema`, `BooleanSchema`, `DateSchema`, `ArraySchema`, `ObjectSchema`, `TupleSchema`, `ValidationError`), and TypeScript/Standard Schema types.

For full signatures and options, see the published type definitions (`lib/index.d.ts`) or the source entrypoint (`src/index.ts`).

## License

MIT
