### Introduction

The library presents the two large groups of features: `Extensions` and `Decoration Helpers`. Features from the first group extend the DevExpress classes with additional functions. Decoration Helpers are convenient for creating reports and can be used instead of DevExpress Report Designer.

In addition, there is a class in the main namespace of library, called `ReportConstants`. This class keeps the defaults and can be used for setting the operational values dependent for all reports, like paper size, orientation and formatting strings.

### Extensions

There are extensions for report's controls, for reports parameters and extensions for add Decoration Helpers into report. All extensions features are stored in `Extensions` folder and are divided into sub-folders.

### Decoration Helpers

Decoration Helpers are the basis for generating the reports. These features implement base hierarchy classes and default classes related to the report's bands. Base classes can be used for implement own design. The default classes can be overridden with additional functionality. Also, there are classes for add calculation in summary of group footer bands.