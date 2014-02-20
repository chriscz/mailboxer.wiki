Mailboxer allows you to customize the title's of your emails through translation strings.
```
t("mailboxer.message_mailer.subject_new", :subject => subject)  
t("mailboxer.message_mailer.subject_reply", :subject => subject)  
```
You can add a `mailboxer.en.yml` file in `config/locales/` directory
```
en:    
  mailboxer:   
    message_mailer:  
      subject_new: "New Notification: %{subject}"  
      subject_reply: "New Reply: %{subject}"  
```