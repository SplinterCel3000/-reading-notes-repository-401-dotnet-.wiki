**SendGrid Email Service**

- SendGrid is a cloud-based email service that provides reliable transactional email delivery and real-time analytics along with flexible APIs that make custom integration easy.

- Use cases

    - Automatically sending receipts or purchase confirmations to customers.
    - Administering distribution lists for sending customers monthly fliers and promotions.
    - Collecting real-time metrics for things like blocked email and customer engagement.
    - Forwarding customer inquiries.
    - Processing incoming emails.

**Referencing**
- The SendGrid NuGet package is the easiest way to get the SendGrid API and to configure your application with all dependencies.



**Creating Email**

- var msg = new SendGridMessage();

msg.SetFrom(new EmailAddress("dx@example.com", "SendGrid DX Team"));

var recipients = new List<EmailAddress>
{
    new EmailAddress("jeff@example.com", "Jeff Smith"),
    new EmailAddress("anna@example.com", "Anna Lidman"),
    new EmailAddress("peter@example.com", "Peter Saddow")
};
msg.AddTos(recipients);

msg.SetSubject("Testing the SendGrid C# Library");

msg.AddContent(MimeType.Text, "Hello World plain text!");
msg.AddContent(MimeType.Html, "<p>Hello World!</p>");


