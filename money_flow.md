```mermaid
sequenceDiagram
    actor Sender as User A (Sender)
    participant Gateway as API Gateway
    participant Transactions as Transaction Service
    participant Accounts as Account Service
    participant Kafka
    participant Fraud as Fraud Detection System
    participant Notifications as Notification Service
    actor Recipient as User B (Recipient)

    Sender->>Gateway: Request money transfer
    Gateway->>Transactions: Initiate transfer
    Note over Transactions: Orchestrate transfer saga
    Transactions->>Accounts: Validate balance and debit sender

    break Sender debit declined
        Accounts-->>Transactions: Debit declined
        Transactions->>Notifications: Send transfer failure notice
        Notifications-)Sender: Deliver transfer failure notice
    end

    Accounts-->>Transactions: Debit confirmed
    Transactions->>Transactions: Save transaction as PROCESSING
    Transactions-)Kafka: Publish Transaction Initiated event
    Kafka-)Fraud: Deliver Transaction Initiated event
    Fraud->>Fraud: Check for suspicious activity
    Fraud-->>Transactions: Report fraud check result

    opt Suspicious activity detected
        Transactions->>Notifications: Send verification OTP
        Notifications-)Sender: Deliver OTP
        Sender->>Gateway: Submit OTP
        Gateway->>Transactions: Forward OTP
        Transactions->>Transactions: Verify OTP
    end

    opt No suspicious activity detected or OTP verified
        Transactions->>Accounts: Credit recipient account
        Accounts-->>Transactions: Report recipient credit outcome
    end

    alt Recipient credit confirmed
        Transactions->>Transactions: Mark transfer as COMPLETED
        Transactions->>Notifications: Send transfer confirmation to sender and recipient
        Notifications-)Sender: Deliver transfer confirmation
        Notifications-)Recipient: Notify recipient that funds are available
    else OTP verification failed or recipient credit declined
        Transactions->>Accounts: Reverse the original sender debit
        Accounts-->>Transactions: Funds restored to sender account
        Transactions->>Transactions: Mark transfer as FAILED

        opt OTP verification failed
            Transactions->>Accounts: Temporarily block sender account
            Accounts-->>Transactions: Account blocked
            Transactions->>Notifications: Send account block notice
            Notifications-)Sender: Deliver account block notice
        end

        Transactions->>Notifications: Send transfer failure and refund confirmation
        Notifications-)Sender: Deliver transfer failure and refund confirmation
    end
```
