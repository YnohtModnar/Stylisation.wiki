**For an understandable and clearer code, you should respect these coding style**
# Indentation

We mostly use K&R (Kernighan and Ritchie) with some modifications about indention:
* No tabs characters are allowed, only spaces.
* 4-spaces indentation
* When you made multi-line statements, the indentation of the next line depends of the context of the statement. I.E if you have a long assignment you can align it to the `=` of the first line, or (if that leads to less lines of code) just indent 1 level further from the first line's indentation level.

```
const int var = smth1 &&
                smth2;
```

or

```
const int var = smth1 +
    smth2 - smth3 * smth4;
```

But if there are braces, the first non-whitespace character should be aligned with the brace level that it is part of:
```
const int var = (smt1 +
                 smth2) * smth3;
```
# Naming
* Class name must start with capital letter.
* Variables, class names and functions are in [camelCase](https://en.wikipedia.org/wiki/Camel_case)
* Preprocessor declaration are in upper-case
* Multiple words in preprocessor declaration must be separated by underscore (`_`) character
* Class attributes should have `m_` as prefix

```
#define PREPOC
#define COMPLEX_PREPROC

class Simple {
private:
    int m_number;
    double m_realNumber;
};

class SecondDegreeFunction {
// a*x^2 + b*x +c
private:
    double m_a;
    double m_b;
    double m_c;
public:
    SecondDegreeFunction(double a = 1, double b = 1, double c = 0): 
                         m_a(a), m_b(b), m_c(c) {}
    double getY(double x) {
        return m_a * x * x + m_b * x + m_c;
    }
};
```
# Braces
* Braces are on same line for single-line statements, but on a new line for multi-line statements:
```
void functionWithSimpleName(const int arg1) {
    [...]
}
``` 
versus
```
void functionWithAVeryVeryVeryLongName(const int arg1, const int arg2,
                                       const int arg3)
{
    [...]
}
```
* Braces are necessary for multi-line blocks or multi-line condition statements:
```
if (cond1 && cond2)
    doSmthWithOneLine();
```
and
```
if (condition) {
    doSmth1();
    doSmth2();
}
```
and
```
if (cond1 &&
    cond2)
{
    doSmth();
}
```
* Switch/case are indented at the same level. Code block is indented one level deeper:
```
switch (a) {
case 1:
    bla();
    break;
case 2:
    anotherBla();
    break;
}
```
If you have trivial blocks you can put all in a single line
```
switch (a) {
case 1: bla(); break;
}
```
# Line length
To support side-by-side files, the line length should not be longer than 80 characters. We advice you to set the line length in your text-editor.
# New line
Use [LF](https://en.wikipedia.org/wiki/Newline#Representation) new line character. Set it in your text-editor.
# Types
* Use `const` if you can and reference to improve performances.
* Use the most adapted OpenCV type in your code (i.e `Point2d` instead of `Mat<float>(2,1)`);
* Use `unsigned` if the values are positives.