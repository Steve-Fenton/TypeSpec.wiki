## No tests run

Check that you have called the `AutoRunner`, the minimal example for running tests are the following three lines.

    import { AutoRunner } from './Scripts/TypeSpec/TypeSpec';

    import './CalculatorSteps';

    AutoRunner.run(
        '/Specifications/Basic.txt'
    );

## No step definition defined

This message is displayed when no step definition could be matched to the specification.

The message is accompanied by the code you need to drop into a step definition class.

If you have placed the step into your step definition class, check the following:

### Import the Step Definitions

Don't forget to import the module containing the step definitions using the following special syntax:

    import './CalculatorSteps';

This special form of import prevents the TypeScript compiler from optimizing away the import due to no apparent references in your code.

