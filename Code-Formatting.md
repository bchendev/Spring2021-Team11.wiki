# Code Formatting

## Javascript

Copy and paste your html, javascript, and css code into [Prettier.io's Playground](https://prettier.io/playground/#N4Igxg9gdgLgprEAuEIA0IIAcYEtoDOyoAhgE5kQDuACuQkSiQDZUkCeRGARmSWAGs4MAMpZ+uKAHNkMMgFc4GOAFtucACYbNAGRLT5JKXABiEMipIw805CBLyYEdCAAWMFcwDqr3PALiYHAiDH64AG5+7HYEcrhgMC6SBHBkMDR8UpbIAGYsKRgAVgQAHgBCfILCIiQqcDqScLn5SiDFJSKSUsxwAIryEPDNzAUg4mQpZHY5zNQuWGSSMF64GjCuyAAcAAwYCxApXnxYdgtwk+FNGACOA-AZ2Iz2BAC0UHCami5kcLe4PxkjNkkHkRq0UipcLIFOCuj1+oMmkg5IoMDASNwVmsNkgAExovi4ZhdADCEBUwJA5wArC55CkACoYxig0bhRQASSg2lgIjAixwAEFuSIYOwesMUgBfKVAA) on the left side. The code or an error will appear on the right side. Please make sure all errors are gone before submitting your code.


## Java
We use a jar file provided by [Google](https://github.com/google/google-java-format) to automatically format our code. This `format-java.sh` script will search for all changed Java files known by Git and format them according to the [Google Java style guide](https://google.github.io/styleguide/javaguide.html).

Usage:

1. [First time only] Use `chmod +x tools/format-java.sh` in your terminal in the repo's root directory to allow you to run the format-java.sh script directly. This is a Unix command that sets the permission of the script to allow execution.
1. Add any changes to git so that git is aware of them: `git add .`
1. Run the script from the root directory `tools/format-java.sh`.