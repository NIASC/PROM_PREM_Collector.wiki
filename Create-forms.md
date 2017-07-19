__DISCLAIMER:__ The latest version of the `devel` branch introduced the `ViewData` class and many small changes scattered arround the source code. As such the information provided by this wiki page may not be accurate for the `devel` branch.

# Table of Contents
+ [[Using existing form data types|Create forms#using-existing-form-data-types]]
    + [[Example|Create forms#example]]
+ [[Create new form data types|Create forms#create-new-form-data-types]]
    + [[Example|Create forms#example-1]]
        + [[The data container|Create forms#the-data-container]]
        + [[The displayable wrapper|Create forms#the-displayable-wrapper]]

# Using existing form data types
Follow these steps to create a form using existing form data types:
1. Create a function that initializes the form.
1. Create a new `Form` object (located in package `core.containers`) that will hold the entries.
1. Create as many `FormContainer` object as you want (they should be located in package `core.containers.form`) and add them to the `Form` object you created.
1. Create a new function that takes a `Form` object as its only argument and return a `RetFunContainer` (located in core.interfaces.UserInterface). This function should check that the user input is valid. (The user interface will make sure that all mandatory entries have been answered. The form entry object will determine what passes as an answer so that will be done automatically as well.)<br>
Inside this function, create a new `RetFunContainer` object. This object can be initialized with a [Method Reference](http://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html) that stores the method that should be called when this form has been answered. This can be useful if you do not want to return to menu that initialized this form.<br>
The `RetFunContainer` object is also used to let the user interface know that the form entries was accepted by turning on (i.e. set to `true`) the flag `valid` flag in `RetFunContainer`. This flag should be turned off (i.e. set to `false`) by default and should the user input for some entry not be valid there is also a message `message` in `RetFunContainer` that can be used to let the user know why that input was invalid.
1. Inside the function that initializes the form, call `presentForm` (defined in the interface `core.interfaces.UserInterface`). you should supply as arguments the form, the method reference to the validation function you created earlier.

## Example
This is an example of how to create a new form. This form has one entry; a `FieldContainer` object that has a statement "Foo?" and expects the reply to be "bar" (case insensitive). If the user answered "bar" then `The form entry was valid!` will be printed to the standard output. Note that a form does not need to be put in a class of their own.
```java
/**
 * An example of how to create a new form.
 */
class NewForm
{
    private UserInterface ui;

    public NewForm(UserInterface ui)
    {
        this.ui = ui;
    }
    /**
     * This method should be called by the user interface.
     * It initializes the form and adds the various form entries as well
     * as passing the form to the user interface.
     */
    public void initForm()
    {
        Form form = new Form();
        Form f = new Form();
        FieldContainer foobar = new FieldContainer(false, false, "Foo?");
        f.insert(foobar, Form.AT_END);
        ui.displayForm(form. this::validateForm, false);
    }

    /**
     * The user interface will call this function when all mandatory form
     * entries have been filled.
     */
    private RetFunContainer validateForm(Form form)
    {
        RetFunContainer rfc = new RetFunContainer(this::afterFormAccepted);
        form.jumpTo(Form.AT_BEGIN);
        FieldContainer name = (FieldContainer) form.currentEntry();
        String answer = name.getEntry();
        if (!answer.equalsIgnoreCase("bar"))
            rfc.message = "The reply should be \"bar\"";
        else
            rfc.valid = true;
        return rfc;
    }

    /**
     * When the the form has been filled in and we consider the entries
     * to be valid this function will be called
     */
    private void afterFormAccepted()
    {
        /* If we don't want to return to where initForm() was
         * called from we could put the reference to this method
         * in RetFunContainer.
         */
        System.out.printf("The form entry was valid!\n");
    }
}
```
# Create new form data types
In order to create a new data type you must create a container for the data type and a displayable wrapper for the data type. If your new form requires more than just a wrapper, such as a completely new displayable component, it is recommended to make that component a part of the `implementation.containerdisplay.extended` package to keep the wrapper small and easy to read.<br>
Follow these steps to create a new data type:
1. Create a container for the data type. This container should inherit from `FormContainer` (located in package `core.containers.form`).
1. Create a displayable wrapper for your new data type. This wrapper should implement the `FormComponentDisplay` interface (located in `core.interfaces.UserInterfaces`) and have a constructor that takes the container as an argument. For simplicity it should be its only argument which should become clear in the next step.
1. In `getDisplay(FormContainer fc)` (located in implementation.containerdisplay.ContainerDisplays` add a case as shown below.
```java
        else if (fc instanceof MyNewContainer)
            return new MyNewDisplay((MyNewContainer) fc);
``` 
## Example
This is an example of how to create a new form data type called `MyNewContainer` and a displayable Swing wrapper for that data type called `MyNewDisplay`.
### The data container
```java
/**
 * The Data container
 */
public class MyNewContainer extends FormContainer
{
    private Object entry;

    public MyNewContainer(boolean allowEmpty, String statement,
            String description)
    {
        super(allowEmpty);
    }

    @Override
    public Object clone()
    {
        return new MyNewContainer(allowEmpty);
    }

    @Override
    public boolean hasEntry()
    {
        return entrySet && (allowEmpty || entry != null);
    }

    @Override
    public Object getEntry()
    {
        return entry;
    }

    public boolean setEntry(Object entry)
    {
        this.entry = entry;
        return true;
    }
}
```
### The displayable wrapper
```java
public class MyNewDisplay extends JPanel implements FormComponentDisplay
{
    private MyNewContainer mnc;
    private JTextField answer;

    public MyNewDisplay(MyNewContainer mnc)
    {
        this.mnc = mnc;
        setLayout(new BorderLayout());
        add(new JLabel("Enter Something: "), BorderLayout.WEST);
        answer = new JTextField();
        add(answer, BorderLayout.CENTER);
    }

    @Override
    public boolean fillEntry()
    {
        mnc.setEntry(answer.getText());
    }

    @Override
    public boolean entryFilled()
    {
        return mnc.hasEntry();
    }
}
```