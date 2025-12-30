This document explains how alert emails are delivered using AWS SNS topics, including process kill alerts, email limits, and user subscription steps.

---

## 🔔 Alert Email Flow

- All alert mails are sent to an SNS topic named `AlertEmail-<Contract-ID>`
- Process kill alerts follow the same notification flow
- Emails are delivered only to subscribed users

---

## 📌 Alert Rules

- Alert mail is sent via AlertEmail SNS topic
- Process kill alert is also sent via AlertEmail SNS topic
- Background process kill emails are limited
  - Maximum 3 emails per process
  - Prevents repeated or spam notifications

---

## 🧩 SNS Topic Naming Structure

Each contract has its own SNS topic.

### Topic Format

```
AlertEmail-<ContractID>
```

### Example

```
AlertEmail-******-****-****-****-**********
```

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/alertsns/01.png)

---

## 👤 User Email Subscription (Required)

Users must subscribe to the SNS topic to receive alert emails.

---

## 🛠️ How to Create an Email Subscription

### Steps

1. Open AWS SNS Console
2. Select the topic:
   ```
   AlertEmail-<ContractID>
   ```
3. Click Create subscription

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/alertsns/02.png)

4. Set values:
   - Protocol: Email
   - Endpoint: User email ID

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/alertsns/03.png)

5. Click Create subscription

---

## 📩 Email Confirmation

![Image](https://github.com/AK-Khalis/aida_wiki/blob/main/alertsns/04.png)

- AWS sends a confirmation email to the user
- User must click Confirm subscription
- After confirmation, alert emails will be delivered

---

## ✅ Summary

| Feature | Details |
|--------|--------|
| Alert delivery | AWS SNS |
| Topic name | AlertEmail-<ContractID> |
| Process kill alerts | Sent via same topic |
| Kill alert limit | Max 3 per process |
| Subscription protocol | Email |
| Confirmation required | Yes |

---

## 📎 Notes

- Unconfirmed subscriptions will not receive alerts
- Multiple users can subscribe to the same topic
- Email limits prevent alert flooding
