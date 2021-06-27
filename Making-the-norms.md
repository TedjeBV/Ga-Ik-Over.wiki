# Norm files
The norms live in the norm files. These are just (normal) JS files that get imported via HTML.

## Structure
The norm file should have:
* A global variable called `norm`
* In the `norm` there should be two arrays with functions (unnamed)
* 1 array is called `pass` and the other `fail`

## Function return values
A function should always return `true` or `false`. It should return `true` when that norm is met.

**NOTE:** This means that for the `pass` functions, `true` is positive for the student and for the `fail` functions, `true` is negative.

## Adding functions to the array
Below is an example of how to add functions to the array
```javascript
norm.pass.push(
    grades => {
        // Your logic
    }
)
```