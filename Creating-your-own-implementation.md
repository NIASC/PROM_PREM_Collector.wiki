# Introduction
This software consists of a _core_ part and an _implementation_ part. The core part should mostly not be required to modify if you just want to create your own implementation using the core part of the program as it is. This is a design choise.
This guide will help you create your own implementation for:
* Database
* Encryption
* Locale
* Registration
* UserInterface
These interfaces are located in the package `core.interfaces`.<br>
The core part of the software will access the implementations of these interfaces by calling the methods in the class `Implementations` (located in `core.interfaces`) so when you create an implementation you should modify the appropriate method to reflect that. For example you will find the method `Database`:
```java
    public static Database Database()
    {
        return MySQL_Database.getDatabase();
    }
```
This means that the database implementation class is called `MySQL_Database` and you create a new object by calling the static method `MySQL_Database.getDatabase()`. In the current implementation the database is a [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) so the constructor is hidden (hence the `MySQL_Database.getDatabase()` instead of `new MySQL_Database()`).
## Database
The new database has to implement the interface `Database` (located in the package `core.interfaces`). The interface defines the methods that the core part of the program use to access the database.
```java
/**
 * An example of how one could implement the Database interface. This
 * implementation uses a fake query-object calld `DatabaseSet`, which
 * represents the data contained in the requested part of the database.
 * The methods `query` and `queryUpdate`_ are not implemented because
 * they depend heavily on what type of database you use.
 */
public class MyDatabase implements Database
{
    public MyDatabase()
    {
    }

    public int addUser(String username,
            String password, String salt, int clinic, String email)
    {
        return new User(0, "username", "password",
                "forename.surname@myclinic.com", "", false);
    }

    public int addQuestionnaireAnswers(Patient patient, List<Object> answers)
    {
        queryUpdate(String.format("INSERT INTO `patients` (`pid`) VALUES (%s)",
                patient.getPersonalNumber());
        queryUpdate(String.format("INSERT INTO `questionnaire_answers` "
                + "(`patient_pnr`, `question0`) VALUES (%s, %s)",
                patient.getPersonalNumber(), answers.get(0));
        return QUERY_SUCCESS;
    }

    public int addClinic(String clinicName)
    {
        queryUpdate(String.format("INSERT INTO `clinics` (`id`, `name`) "
                + "VALUES (NULL, %s)",
                clinicname));
        return QUERY_SUCCESS;
    }

    public HashMap<Integer, String> getClinics()
    {
        DatabaseSet ds = query("SELECT `id`, `name` FROM `clinics`");
        HashMap<Integer, String> clinics = new HashMap<Integer, String>();
        for(DatabaseEntry e : ds.entries())
            ds.put(e.getInt("id"), e.getString("name"));
        return clinics;
    }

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

    public boolean patientInDatabase(String pnr)
    {
        DatabaseSet ds = query("SELECT `pnr` FROM `patients`");
        for(DatabaseEntry e : ds.entries())
            if (e.getString("pnr").equals(pnr))
                return true;
        return false;
    }

    public User setPassword(User user, String oldPass, String newPass,
            String newSalt)
    {
        queryUpdate(String.format(
                "UPDATE `users` SET `password`='%s',`salt`='%s',"
                + "`update_password`=%d WHERE `users`.`name` = '%s'",
		newPass, newSalt, 0, user.getUsername()));
        return getUser(user.getUsername());
    }

    public int getErrorMessages(MessageContainer mc)
    {
        DatabaseSet ds = query("SELECT `code`, `name`, `locale`, `message` "
                + "FROM `error_messages`");
        for(DatabaseEntry e : ds.entries())
            HashMap<String, String> msg = new HashMap<String, String>();
            msg.put(rs.getString("locale"), rs.getString("message"));
            mc.addMessage(rs.getInt("code"), rs.getString("name"), msg);
        return QUERY_SUCCESS;
    }

    public int getInfoMessages(MessageContainer mc)
    {
        DatabaseSet ds = query("SELECT `code`, `name`, `locale`, `message` "
                + "FROM `info_messages`");
        for(DatabaseEntry e : ds.entries())
            HashMap<String, String> msg = new HashMap<String, String>();
            msg.put(rs.getString("locale"), rs.getString("message"));
            mc.addMessage(rs.getInt("code"), rs.getString("name"), msg);
        return QUERY_SUCCESS;
    }

    public int loadQuestions(QuestionContainer qc)
        DatabaseSet ds = query("SELECT `id`, `type`, `optional`, `question`, "
                + "`option0`, `option1`, `option2`, `max_val`, `min_val`"
                + " FROM `questionnaire`");
        for(DatabaseEntry e : ds.entries())
            qc.addQuestion(rs.getInt("id"), rs.getString("type"),
                    rs.getString("question"), new String[]{
                            rs.getString("option0"),
                            rs.getString("option1"),
                            rs.getString("option2")},
                    rs.getInt("optional") != 0,
                    rs.getInt("max_val"), rs.getInt("min_val"));
        return QUERY_SUCCESS;

    private DatabaseSet query(String request)
    {
        /* sent request to database and return the DatabaseSet */
    }

    private void queryUpdate(String request)
    {
        /* sent update request to database */
    }
}
```

## Enctyption
TBD

## Locale
TBD

## Registration
TBD

## UserInterface
TBD

## Database
TBD

## Database
TBD

## Database
TBD