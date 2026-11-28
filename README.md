Software Design -- Questions and Answers
Original repository:
https://github.com/it24054-cyber/Software-Design-Developing-Questions
Section A -- Short Questions
Q1. What is the input of the software design process?
Answer: The main input of the software design process is the
Software Requirements Specification (SRS). It describes the system's
required functions and constraints. The designer uses it to prepare the
software architecture and detailed design.
Q2. Define coupling.
Answer: Coupling is the degree of dependency between software
modules. Low coupling is preferred because a change in one module has
less effect on other modules.
Q3. Which type of cohesion is the highest and most desirable?
Answer: Functional cohesion is the highest and most desirable
type. It means all elements of a module work together to perform one
specific task.
Q4. In a layered architecture, on which layer may a given layer depend?
Answer: In a strict layered architecture, a layer may depend on the
layer directly below it. This reduces dependency between distant layers.
Q5. In MVC, which component takes user input and updates the model?
Answer: The Controller receives and processes user input. It may
then update the Model and select the View that displays the result.
Q6. Name the three categories of GoF design patterns.
Answer: 1. Creational patterns 2. Structural patterns 3. Behavioral
patterns
Q7. State the intent of the Singleton pattern.
Answer: The Singleton pattern ensures that a class has only one
instance and provides a global point of access to that instance.
Q8. What does the Identity Field pattern store in an object?
Answer: It stores the unique identifier (primary key) of the
corresponding database row in an object. This allows the object to be
linked to its database record.
Q9. Name the three inheritance-mapping patterns used in O/R mapping.
Answer: 1. Single Table Inheritance 2. Class Table Inheritance 3.
Concrete Table Inheritance
Q10. Name any two UI design principles.
Answer: 1. Consistency: Similar elements and actions should
behave in the same way. 2. Learnability: The interface should be
easy for new users to understand.
Section B -- Descriptive Questions
Q11. Compare coupling and cohesion. Explain why low coupling with high cohesion indicates a good design. Also explain CBO, WMC, and LCOM2.
Answer:

1. Coupling: Coupling means the degree of dependency between
different modules. Low coupling means modules are less dependent on each
other.

2. Cohesion: Cohesion means how closely the elements inside a module
are related. High cohesion means a module focuses on one clear
responsibility.

Why low coupling and high cohesion are desirable: - Low coupling
makes modules easier to change independently. - High cohesion makes each
module easier to understand and test. - Together, they improve
maintainability, reusability, and reliability.

3. CBO (Coupling Between Object Classes): It measures how many other
classes a class is connected to or depends on. A high CBO value may
indicate greater coupling.

4. WMC (Weighted Methods per Class): It measures the total
complexity of the methods in a class. A high WMC value may mean the
class is more complex and harder to maintain.

5. LCOM2 (Lack of Cohesion in Methods): It estimates how closely
methods in a class use the same attributes. A lower value generally
indicates better cohesion.

Using the common LCOM2 formula:

LCOM2 = 1 − (Σ maᵢ) / (m × a)

Where m is the number of methods, a is the number of attributes, and
maᵢ is the number of methods that use attribute i.
- LCOM2 = 0: In this formula, every method uses every attribute;
  this indicates maximum cohesion.
- LCOM2 = 1: No method uses any attribute; this indicates a
  complete lack of shared attribute use.
Q12. Explain the layered, event-based, and pipes-and-filters architectural styles with examples.
Answer:

1. Layered Architecture

A system is divided into layers. Each layer has a particular
responsibility and normally uses services from the layer below it.

Example: A three-tier web application: - Presentation layer: shows
information to the user. - Business logic layer: processes application
rules. - Data access layer: communicates with the database.

Advantages: It separates responsibilities and makes the system
easier to maintain.

Disadvantages: Extra layers may reduce performance, and a change in
one layer can sometimes affect other layers.

2. Event-Based Architecture

In this architecture, components communicate by producing and responding
to events. The event producer does not need to know every component that
responds to the event.

Example: When a user clicks a button, the interface produces a click
event. A listener receives it and performs the required action.

Advantages: Components are loosely connected and can be extended
independently.

Disadvantages: It may be difficult to follow the complete flow of
events and debug the system.

3. Pipes-and-Filters Architecture

Data passes through a sequence of independent processing units called
filters. Pipes carry the output of one filter to the next filter.

Example: A data-processing program may read a file, filter unwanted
records, sort the remaining records, and then display them.

Advantages: Filters can be reused and rearranged.

Disadvantages: Converting data between filters may add overhead, and
this style is not suitable for every application.
Q13. Explain the Strategy and Template Method patterns. Give their benefits, liabilities, and one key difference.
Answer:

1. Strategy Pattern

Intent: The Strategy pattern defines a family of algorithms, places
each algorithm in a separate class, and makes them interchangeable.

Example: A payment application may use different payment strategies,
such as card payment or mobile payment.

Benefits: - Algorithms can be changed without changing the context
class. - New algorithms can be added easily. - It reduces complex
conditional statements.

Liabilities: - It may create many additional classes. - The client
or context must select a suitable strategy. - Different strategies may
require a common interface that is not always easy to design.

2. Template Method Pattern

Intent: The Template Method pattern defines the main steps of an
algorithm in a parent class. Subclasses implement or redefine selected
steps.

Example: A parent class may define the steps for preparing a report,
while subclasses provide different ways to collect or format data.

Benefits: - Common algorithm steps can be reused. - It avoids
repeated code. - It keeps the overall algorithm structure consistent.

Liabilities: - It depends on inheritance. - Subclasses must
understand which steps can be overridden. - Changes to the parent class
may affect its subclasses.

Key difference:
  Strategy Pattern                   Template Method Pattern
  Uses composition.                  Uses inheritance.

  A separate strategy object         A subclass changes selected steps
provides the algorithm.            of the parent algorithm.
Algorithms can be switched by      The algorithm structure is defined
changing the strategy object.      by the parent class.
Q14. Explain Single Table, Class Table, and Concrete Table Inheritance with one advantage and one disadvantage of each.
Answer:

1. Single Table Inheritance

All classes in an inheritance hierarchy are stored in one database
table. A type or discriminator column identifies the class of each row.
- Advantage: Data can often be retrieved without joins.
- Disadvantage: The table may contain many columns that are empty
  for some types of objects.
2. Class Table Inheritance

Each class has its own table. A subclass table stores its own fields and
uses a key that links it to the parent-class table.
- Advantage: The database structure avoids many unused columns and
  represents class relationships clearly.
- Disadvantage: Retrieving a complete subclass object may require
  joins across multiple tables.
3. Concrete Table Inheritance

Each concrete class has its own table. Each table stores the fields
required by that class, including inherited fields.
- Advantage: A concrete object can often be retrieved from one
  table without joins.
- Disadvantage: Common fields are repeated in different tables,
  making updates more difficult.
Q15. Explain any three UI design principles and any three UI interaction modalities.
Answer:

A. Three UI Design Principles

1. Consistency: Similar buttons, menus, colors, and actions should
behave in similar ways throughout the application. It helps users learn
the interface.

2. Learnability: A user should be able to understand and use the
interface easily, even when using it for the first time.

3. Recoverability: The system should help users correct mistakes.
For example, an Undo option allows a user to reverse an action.

B. Three UI Interaction Modalities

1. Menu Selection: Users select an action from a list of options.
Example: choosing "Save" from a File menu.

2. Form Fill-in: Users enter information into fields. Example:
entering a name, email, and password in a registration form.

3. Direct Manipulation: Users interact directly with visible objects
on the screen. Example: dragging a file into a folder.
