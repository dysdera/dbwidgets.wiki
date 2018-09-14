# ButtonBar

Provides navigation and function buttons to manage a java.sql.ResultSet.
Does some preliminary processing when a button is pressed and then fires an ActionEvent.  The type of further processing required can be determined by examining the ActionCommand of the event.
![ButtonBar](../images/ButtonBar.png)

## Buttons
* First - moves the ResultSet to the first record.  First and Previous buttons are disabled.  Sends ActionCommand "RECORD_CHANGED"
* Previous - moves to previous record .  If on the first record First and Previous buttons are disabled.  Sends ActionCommand "RECORD_CHANGED"
* New - disables all but the Save and Cancel buttons.  Sends ActionCommand "NEW"
* Edit - disables all but the Save and Cancel buttons.  Sends ActionCommand "EDIT"
* Delete - opens confirm dialogue.  If delete is confirmed the current record is deleted.  Sends ActionCommand "RECORD_CHANGED"
* Save - updates the record count.  Sends ActionCommand "SAVE"
* Cancel - enables all function buttons.  Sends ActionCommand "RECORD_CHANGED"
* Next - moves to next record.  If on the last record Next and Last buttons are disabled.  Sends ActionCommand "RECORD_CHANGED"
* Last - moves to last record.  Next and Last buttons are disabled.  Sends ActionCommand "RECORD_CHANGED"

An absolute record can be chosen by entering a number in the Record text box and pressing return.    Sends ActionCommand "RECORD_CHANGED".  Non numeric values are ignored.  If the value entered is greater than the record count the ResultSet is moved to the last record.

## Use

    private kw.database.widgets.ButtonBar buttonBar;  
    buttonBar = new kw.database.widgets.ButtonBar();

    public constructor() {
        initComponents();
        buttonBar.setResultSet(rs);
        buttonBar.addActionListener(buttonListener);
        ...
        ActionListener buttonListener = new ActionListener() {
            public void actionPerformed(ActionEvent ae) {
                switch (ae.getActionCommand()) {
                    case "RECORD_CHANGED":
                        //code to display current record on form
                        break;
                    case "NEW":
                        //code to clear form fields
                        break;
                    case "EDIT":
                        //
                        break;
                    case "SAVE":
                        //code to save new or edited record
                        break;
                }
            }
        };
        ...  
