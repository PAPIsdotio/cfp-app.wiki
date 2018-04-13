Implement improvements either on RubyCentral or Devoxx app. Another idea would be to use https://developer.typeform.com/ (and integrate their SDK) for easy customization of the form?

Priority:

- Login:
  - Add regular email/password login, as these guys do: [http://cfp.rubyconf.org/users/sign_in](http://cfp.rubyconf.org/users/sign_in) . Supposedly they are based on the same cfp-app repo as us, but we don't have this login option... We could try to contact them, to clarify how they do it?
  - Reactivate Google and Github as login methods?
- If we allow authentication via external accounts (e.g. Twitter, LinkedIn), have a way to ask authors to provide an email address — and use that for emails sent to them, instead of the default one associated to the account they use for login!
- Add drop down menu for authors to indicate who's the main audience for their talk.
- Make public comments anonymous. Change name to "Reviewers Comments".
- Only show the graph with history of number of submissions to admins (not to general public)?


Other ideas / nice to have:

- Send reminders to reviewers
- Add dropdown menus to ask how technical presentation is, and if it includes a demo (which?)
- Add photo of a speaker on stage, on the main page where the guidelines are
- Customize "CFPApp" in the top left corner to "PAPIs CfP"
- Send email confirmation after proposal was submitted
- Find how we can customize text on http://cfp.papis.io/events/connect-sao-paulo-2017/proposals/new such as “What is your talk about?” and “Provide a concise description for the program […]”, so that it matches our indications in the guidelines; remind author that presentation is 20' when they write outline; exact text TBD later.
- Get notifications (sent to Slack via Mailclark) when speakers confirm or withdraw, or when they change abstract, title, etc.
- How to get CfP notifications sent to a custom email address? configured in Heroku? (doesn’t seem to be in the code)
- Remove ability to add more than 1 speaker
- Add ability to upload pdf paper?
- Add ability to upload slides (which should be sent to Google Drive) and specify info regarding talk (see Wufoo form: permission to share slides, interested in proceedings, etc.)
- Make Tags compulsory