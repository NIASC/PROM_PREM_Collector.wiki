# Table of Contents
+ [[Introduction|Creating your own implementation#introduction]]
+ [[Database|Creating your own implementation#database]]
+ [[Encryption|Creating your own implementation#encryption]]
+ [[Locale|Creating your own implementation#locale]]
+ [[Registration|Creating your own implementation#registration]]
+ [[User interface|Creating your own implementation#user-interface]]

# Introduction
This software consists of a _core_ part and an _implementation_ part. The core part should mostly not be required to modify if you just want to create your own implementation using the core part of the program as it is. This is a design choise.
This guide will help you create your own implementation for:
* Database
* Encryption
* Locale
* Registration
* User interface

These interfaces are located in the package `core.interfaces`.<br>
The core part of the software will access the implementations of these interfaces by calling the methods in the class `Implementations` (located in `core.interfaces`) so when you create an implementation you should modify the appropriate method to reflect that. For example you will find the method `Database`:
```java
    public static Database Database()
    {
        return MySQL_Database.getDatabase();
    }
```
This means that the database implementation class is called `MySQL_Database` and you create a new object by calling the static method `MySQL_Database.getDatabase()`. In the current implementation the database is a [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) so the constructor is hidden (hence the `MySQL_Database.getDatabase()` instead of `new MySQL_Database()`).<br><br>
Note that none of the examples below use any kind of error handling and that they might not work directly if you use them as they appear here. They are only ment to be a skeleton for how an implementation could look so you don't have to look at the current implementation (which in some cases are hundreds of lines) to get an understanding for how they work.
## Database
The new database has to implement the interface `Database` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the database.
```java
/**
 * An example of how one could implement the Database interface. This
 * implementation uses a fake query-object calld "DatabaseSet", which
 * represents the data contained in the requested part of the database.
 * The methods "query" and "queryUpdate" are not implemented because
 * they depend heavily on what type of database you use.
 */
public class MyDatabase implements Database
{
    public MyDatabase()
    {
    }

    @Override
    public boolean addUser(String username,
            String password, String salt, int clinic, String email)
    {
        queryUpdate(String.format("INSERT INTO `users` (`clinic_id`, `name`, "
                + "`password`, `email`, `registered`, `salt`, "
                + "`update_password`) VALUES ('%d', '%s', '%s', '%s', '%s', "
                + "'%s', '%d')",
                clinic, username, password, email, "1970-01-01", salt, 1));
        return true;
    }

    @Override
    public boolean addQuestionnaireAnswers(Patient patient, List<Object> answers)
    {
        queryUpdate(String.format("INSERT INTO `patients` (`pid`) VALUES (%s)",
                patient.getPersonalNumber());
        queryUpdate(String.format("INSERT INTO `questionnaire_answers` "
                + "(`patient_pnr`, `question0`) VALUES (%s, %s)",
                patient.getPersonalNumber(), answers.get(0));
        return true;
    }

    @Override
    public boolean addClinic(String clinicName)
    {
        queryUpdate(String.format("INSERT INTO `clinics` (`id`, `name`) "
                + "VALUES (NULL, %s)", clinicname));
        return true;
    }

    @Override
    public Map<Integer, String> getClinics()
    {
        DatabaseSet ds = query("SELECT `id`, `name` FROM `clinics`");
        Map<Integer, String> clinics = new TreeMap<Integer, String>();
        for(DatabaseEntry e : ds.entries())
            ds.put(e.getInt("id"), e.getString("name"));
        return clinics;
    }

    @Override
    public User getUser(String username)
    {
        User user;
        DatabaseSet ds = query("SELECT `clinic_id`, `name`, `password`, "
                + "`email`, `salt`, `update_password` FROM `users`");
        for(DatabaseEntry e : ds.entries())
            if (e.getString("name").equals(username))
            {
                user = new User(e.getInt("clinic_id"), e.getString("name"),
                        e.getString("password"), e.getString("email"),
                        e.getString("salt"), e.getInt("update_password") != 0);
                break;
            }
        return user;
    }

    @Override
    public boolean patientInDatabase(String pnr)
    {
        DatabaseSet ds = query("SELECT `pnr` FROM `patients`");
        for(DatabaseEntry e : ds.entries())
            if (e.getString("pnr").equals(pnr))
                return true;
        return false;
    }

    @Override
    public User setPassword(User user, String oldPass, String newPass,
            String newSalt)
    {
        queryUpdate(String.format(
                "UPDATE `users` SET `password`='%s',`salt`='%s',"
                + "`update_password`=%d WHERE `users`.`name` = '%s'",
		newPass, newSalt, 0, user.getUsername()));
        return getUser(user.getUsername());
    }

    @Override
    public boolean getErrorMessages(MessageContainer mc)
    {
        DatabaseSet ds = query("SELECT `code`, `name`, `locale`, `message` "
                + "FROM `error_messages`");
        for(DatabaseEntry e : ds.entries())
        {
            Map<String, String> msg = new HashMap<String, String>();
            msg.put(e.getString("locale"), e.getString("message"));
            mc.addMessage(e.getInt("code"), e.getString("name"), msg);
        }
        return true;
    }

    @Override
    public boolean getInfoMessages(MessageContainer mc)
    {
        DatabaseSet ds = query("SELECT `code`, `name`, `locale`, `message` "
                + "FROM `info_messages`");
        for(DatabaseEntry e : ds.entries())
        {
            Map<String, String> msg = new HashMap<String, String>();
            msg.put(e.getString("locale"), e.getString("message"));
            mc.addMessage(e.getInt("code"), e.getString("name"), msg);
        }
        return true;
    }

    @Override
    public boolean loadQuestions(QuestionContainer qc)
    {
        DatabaseSet ds = query("SELECT `id`, `type`, `optional`, `question`, "
                + "`option0`, `option1`, `option2`, `max_val`, `min_val`"
                + " FROM `questionnaire`");
        for(DatabaseEntry e : ds.entries())
        {
            qc.addQuestion(e.getInt("id"), e.getString("type"),
                    e.getString("question"), Arrays.asList(
                            e.getString("option0"),
                            e.getString("option1"),
                            e.getString("option2")),
                    e.getInt("optional") != 0,
                    e.getInt("max_val"), e.getInt("min_val"));
        }
        return true;
    }

    @Override
    public boolean loadQResultDates(User user, TimePeriodContainer tpc)
    {
        DatabaseSet ds = query(s, String.format(
                "SELECT `date` FROM `questionnaire_answers` WHERE `clinic_id` = %d",
                user.getClinicID()));
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
        for(DatabaseEntry e : ds.entries())
        {
            Calendar cal = new GregorianCalendar();
            cal.setTime(sdf.parse(e.getString("date")));
            tpc.addDate(cal);
        }
        return true;
    }
	
    @Override
    public boolean loadQResults(User user, Calendar begin, Calendar end,
            List<Integer> questionIDs, StatisticsContainer container)
    {
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
        List<String> lstr = new ArrayList<String>();
        for (Iterator<Integer> itr = questionIDs.iterator(); itr.hasNext();)
            lstr.add(String.format("`question%d`", itr.next()));
        DatabaseSet ds = query(s, String.format(
                "SELECT %s FROM `questionnaire_answers` WHERE `clinic_id` = %d "
                    + "AND `date` BETWEEN '%s' AND '%s'",
                String.join(", ", lstr), user.getClinicID(),
                sdf.format(begin.getTime()),
                sdf.format(end.getTime())));
        for(DatabaseEntry e : ds.entries())
        {
            for (Iterator<Integer> itr = questionIDs.iterator(); itr.hasNext();)
            {
                int qid = itr.next();
                Question q1 = qc.getQuestion(qid);
                String q = String.format("question%d", qid);
                container.addResult(q1, getQFormat(rs.getString(q)));
            }
        }
        return true;
    }

    private DatabaseSet query(String request)
    {
        /* send request to database and return the DatabaseSet */
    }

    private void queryUpdate(String request)
    {
        /* send update request to database */
    }

    private Object getQFormat(String str)
    {
        /* decode the format from a database entry to
         * an actual object.
         */
    }
}
```

## Encryption
The new encryption has to implement the interface `Encryption` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the encryption.
```java
/**
 * This is an example of how to implement an encryption class that does
 * nothing. If you for example use the https protocol to send data or
 * maybe your database can encrypt the data for you this might be how
 * you implement this class.
 */
public class MyEncryption implements Encryption
{
    public String hashString(String s, String salt)
    {
        return s + salt;
    }

    public String getNewSalt()
    {
        return "";
    }

    public String encryptMessage(String prepend, String message, String append)
    {
        return prepend + message + append;
    }
}
```

## Locale
The new locale has to implement the interface `Locale` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the locale.
```java
/**
 * This is an example of how you could implement the Locale interface
 * that accepts national identification number formats "yymmddxxxx",
 * "yymmdd-xxxx", "yyyymmddxxxx", "yyyymmdd-xxxx" and converts them
 * into the format "yyyymmdd-xxxx".
 */
public class MyLocale implements Locale
{
    public String formatPersonalID(String pID)
    {
        switch(pID.length())
        {
        case 10: // yymmddxxxx
            return String.format(%s%s-%s, "19", pID.substring(0, 6),
                    pID.substring(pID.length()-4));
        case 11: // yymmdd-xxxx
            return String.format(%s%s, "19", pID);
        case 12: // yyyymmddxxxx
            return String.format(%s-%s, pID.substring(0, 8),
                    pID.substring(pID.length()-4));
        case 13: // yyyymmdd-xxxx
            return pID;
        default:
            return null;
        }
    }
}
```

## Registration
The new registration has to implement the interface `Registration` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the registration.
```java
/**
 * This is an example of how one could implement the Registration
 * interface. This interface asks the user to fill in a simple form
 * and sends this by email to an administrator.
 */
public MyRegistration implements Registration
{
    private UserInterface ui;

    public MyRegistration(UserInterface ui)
    {
        this.ui = ui;
    }

    public void registrationProcess()
    {
        Form form = new Form();
        form.insert(new FieldContainer(false, false, "Name"), Form.AT_END);
        form.insert(new FieldContainer(false, false, "Email"), Form.AT_END);
        form.insert(new FieldContainer(false, false, "Clinic"), Form.AT_END);
        ui.presentForm(form, this::sendRequest, true);
    }

    private RetFunContainer sentRequest(Form form)
    {
        RetFunContainer rfc = new RetFunContainer(null);
        form.jump(Form.AT_BEGIN);
        String[] answers = new String[3];
        for (int i = 0; i < 3; ++i)
        {
            answers[i] = (String) form.currentEntry().getEntry();
            form.jump(Form.AT_NEXT);
        }
        sendEmail(answer[0], answer[1], answer[2]);
    }

    private void sendEmail(String name, String email, String clinic)
    {
        /* Sends an email to an administrator that will process
         * the request and register the user.
         */
    }
}
```

## User interface
The program is designed to work both using a procerural user interface (i.e. display something to the user, wait for the user to respond.) and event-driven (i.e. display something to the user and return; let the user interface continue the execution based on where/what the user does).<br><br>
In the procedural implementation you can choose to have the part of the user interface that accepts input on a separate thread (semi-event-driven) or request input in the same method that displays content and just call functions from there based on what the user select (fully procedural). Beware that the latter option could run into stack overflow issues if the user continuously enters menu after menu for a long time (think of a recursive method without an exit condition) so the first option should be prefered.<br><br>
The new user interface has to implement the interface `UserInterface` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the user interface.
```java
/**
 * An example of how one could implement the UserInterface interface.
 * This example uses a semi-event-driven approach and a command-line
 * method for displaying information an receiving input from the user.
 */
public class MyUserInterface implements UserInterface, Runnable
{
    private UserHandle uh;
    private Form currentForm;
    private boolean showForm;
    private ReturnFunction retfun;
    private Scanner in;

    public MyUserInterface()
    {
        uh = new UserHandle(this);
        currentForm = null;
        retfun = null;
        showForm = false;
        in = new Scanner(System.in);
        (new Thread(this)).start();
    }

    @Override
    public void displayError(String message, boolean popup)
    {
        System.err.printf("%s\n", message);
    }

    @Override
    public void displayMessage(String message, boolean popup)
    {
        System.out.printf("%s\n", message);
    }

    @Override
    public boolean presentForm(Form form, ReturnFunction retfun,
            boolean multiple)
    {
        showForm = true;
        currentForm == form;
        this.retfun = retfun;
        synchronized(this)
        {
            notify();
        }
        return true;
    }

    @Override
    public FormComponentDisplay getContainerDisplay(FormContainer fc)
    {
        if (fc instanceof SingleOptionContainer)
            return new SingleOptionDisplay((SingleOptionContainer) fc);
        else if (fc instanceof FieldContainer)
            return new FieldDisplay((FieldContainer) fc)
        else if (fc instanceof SliderContainer)
            return new SliderDisplay((SliderContainer) fc)
        else
            return null;
    }

    @Override
    public void run()
    {
        lab1: while(true)
        {
            /* Login screen */
            while (!uh.isLoggedIn())
            {
                System.out.printf("Enter 1 to login, 2 to register, "
                        + "anything else to exit\n");
                int option = in.nextInt();
                if (option == 1)
                {
                    System.out.printf("Enter username: ");
                    String username = in.next();
                    System.out.printf("Enter password: ");
                    String password = in.next();
                    uh.login(username, password);
                }
                else if (option == 2)
                    synchronized(this)
                    {
                        uh.register();
                        showCurrentForm();
                    }
                else
                    break lab1;
            }
            /* Welcome screen / main menu */
            while(uh.isLoggedIn())
            {
                System.out.printf("Enter 1 to start questionnaire, "
                        + "anything else to exit\n");
                int option = in.nextInt();
                if (option == 1)
                {
                    synchronized(this)
                    {
                        uh.startQuestionnaire();
                        showCurrentForm();
                    }
                }
                else
                    uh.logout();
            }
        }
    }

    /**
     * Displays the current form if possible.
     */
    private synchronized void showCurrentForm()
    {
        if (!showForm || currentForm == null)
            try {
                wait();
            } catch (InterruptedException ie) {}
        /* check if we were notified because
         * there is a form to display.
         */
        if (showForm && currentForm != null)
        {
            HashMap<Integer, ExtraImplementation> components
                    = fillContents(form);
            int nEntries = components.size();

            int cIdx = 0;
            boolean allFilled = false;
            while(!allFilled)
            {
                components.get(cIdx).present();
                components.get(cIdx).fillEntry();
                int nextComponent = getNextUnfilledEntry(
                        cIdx, components);
                if (nextComponent == cIdx)
                    allFilled = true;
                else
                    cIdx = nextComponent;
            }
            /* form has been filled, now call the return function */
            if (retfun != null)
            {
                RetFunContainer rfc = retfun.call(currentForm);
                if (rfc.valid)
                { /* form entries was accepred */
                    showForm = false;
                    currentForm = null;
                    if (rfc.nextfunc != null)
                        rfc.nextfunc.call();
                }
                else if (rfc.message != null)
                    displayError(rfc.message);
            }
        }
    }

    /**
     * Create a map with displayable wrappers for the
     * form containers.
     */
    private HashMap<Integer, ExtraImplementation> fillContents(Form form)
    {
        HashMap<Integer, ExtraImplementation> contents =
                new HashMap<Integer, ExtraImplementation>();
        int id = 0;
        form.jumpTo(Form.AT_BEGIN);
        do
        {
            contents.put(id++, form.currentEntry().getDisplayable(this));
        } while(!form.endOfForm() && form.nextEntry() != null);
        return contents;
    }

    /**
     * get the next entry index.
     */
    private int getNextEntry(int cIndex, int nEntries, int steps,
            boolean wrap)
    {
        if (wrap)
            return (cIndex + steps + nEntries) % nEntries;

        if (cIndex + steps >= nEntries)
            return cIndex;
        else if (cIndex + steps < 0)
            return 0;
        else
            return cIndex + steps;
    }

    /**
     * This is an extra interface that requires the displayable
     * wrappers to also provide a method of displaying the
     * containers.
     */
    private interface ExtraImplementation extends FormComponentDisplay
    {
        public void present();
    }

    /**
     * Display wrapper for SingleOptionContainer objects.
     */
    private class SingleOptionDisplay implements ExtraImplementation
    {
        SingleOptionContainer soc;
        int responseID;
        
        SingleOptionDisplay(SingleOptionContainer soc)
        {
            this.soc = soc;
        }

        @Override
        public boolean fillEntry()
        {
            return soc.setSelected(responseID);
        }

        @Override
        public boolean entryFilled() 
        {
            return soc.hasEntry();
        }

        @Override
        public void present()
        {
            HashMap<Integer, String> opt = soc.getSOptions();
            Integer selected = soc.getSelected();
            for (Entry<Integer, String> e : opt.entrySet())
                System.out.printf(" %d : %s\n", e.getKey(), e.getValue());
            responseID = in.nextInt();
        }
    }

    /**
     * Display wrapper for FieldContainer objects.
     */
    private class FieldDisplay implements ExtraImplementation
    {
        FieldContainer fc;
        String entry;
        
        FieldDisplay(FieldContainer fc)
        {
            this.fc = fc;
            entry = null;
        }

        @Override
        public boolean fillEntry()
        {
            return fc.setEntry(entry);
        }

        @Override
        public boolean entryFilled()
        {
            fillEntry();
            return fc.hasEntry();
        }

        @Override
        public void present()
        {
            System.out.printf("%s: ", fc.getStatement());
            entry = in.nextLine();
        }
    }

    /**
     * Display wrapper for SliderContainer objects.
     */
    private class SliderDisplay implements ExtraImplementation
    {
        SliderContainer sc;
        Integer entry;
        
        SliderDisplay(SliderContainer sc)
        {
            this.ui = ui;
            this.sc = sc;
            entry = null;
        }

        @Override
        public boolean fillEntry()
        {
            if (entry == null)
                return;
            return sc.setEntry(entry);
        }

        @Override
        public boolean entryFilled()
        {
            fillEntry();
            return sc.hasEntry();
        }

        @Override
        public void present()
        {
            System.out.printf("%s\n\tMax: %d\n\tMin: %d\n)", sc.getStatement(),
                sc.getUpperBound(), sc.getLowerBound());
            entry = in.nextInt();
        }
    }
}
```
