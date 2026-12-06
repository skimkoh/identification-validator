# identification-validator

[![NPM Version](https://img.shields.io/npm/v/identification-validator)](https://www.npmjs.com/package/identification-validator)

A simple TypeScript utility library to validate Singapore NRIC or FIN.

---

### Features
- Validates NRIC and FIN numbers, or both (including M series)
- Strongly typed
- Tested with Vitest

---

### Installation

```bash
npm install identification-validator
```

---

### Usage

#### Validate an NRIC or FIN (or both)

```ts
import { Validator } from 'identification-validator';  // import the library

// validation of NRIC
console.log(Validator.isValidNRIC("S1234567D")) // will return true

// validation of FIN
console.log(Validator.isValidFIN("F1234567N")) // will return true

// validation of FIN / NRIC
console.log(Validator.isValidId("F1234567N")) // will return true

// check whether a value has the expected NRIC / FIN format (does not verify its checksum)
console.log(Validator.isLikelyId("F1234567N")) // will return true

// check whether a value has the expected NRIC or FIN format, respectively
console.log(Validator.isLikelyNRIC("S1234567D")) // will return true
console.log(Validator.isLikelyFIN("F1234567N")) // will return true

// null and undefined are treated as invalid input
console.log(Validator.isValidId(null)) // will return false
```

#### Generate a random NRIC / FIN

```ts
import { Validator } from 'identification-validator';  // import the library

// generate a random NRIC
console.log(Validator.generateNRIC()); // give a random NRIC, with a random starting valid series

// generate a random FIN
console.log(Validator.generateFIN()) // give a random FIN, with a random starting valid series

console.log(Validator.generateId()) // give a random ID (NRIC or FIN), with a random starting valid series

```

---

### Methods

| Name          | Arguments    | Example  | Remarks | 
|---------------|---------------|-----------|-------|
| isValidNRIC   | `string \| null \| undefined` | `Validator.isValidNRIC("S1234567D")`  | Checks whether the given input is a valid NRIC and returns a boolean response; nullish input returns `false` |
| isValidFIN     | `string \| null \| undefined` | `Validator.isValidFIN("F1234567N")`  | Checks whether the given input is a valid FIN and returns a boolean response; nullish input returns `false` |
| isValidId     | `string \| null \| undefined` | `Validator.isValidId("F1234567N")`  | Checks whether the given input is a valid NRIC / FIN and returns a boolean response; nullish input returns `false` |
| isLikelyId     | `string \| null \| undefined` | `Validator.isLikelyId("F1234567N")`  | Checks whether the input has the expected NRIC / FIN format and prefix; does not verify the checksum |
| isLikelyNRIC     | `string \| null \| undefined` | `Validator.isLikelyNRIC("S1234567D")`  | Checks whether the input has the expected NRIC format and prefix; does not verify the checksum |
| isLikelyFIN     | `string \| null \| undefined` | `Validator.isLikelyFIN("F1234567N")`  | Checks whether the input has the expected FIN format and prefix; does not verify the checksum |
| generateNRIC     |  -   | `Validator.generateNRIC()`  |Generates a random NRIC and returns as a string |
| generateFIN     |  -   | `Validator.generateFIN()`  |Generates a random FIN and returns as a string |
| generateId     |  -   | `Validator.generateId()`  |Generates a random NRIC or FIN and returns as a string


### Testing

Run the test suite locally with:

```bash
npx vitest run
```

---

### Issues

Found a bug or have a feature request? Please open an issue and provide a clear description so this can be addressed quickly.
