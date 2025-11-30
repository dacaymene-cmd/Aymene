Function Name: Place Order
Input: Customer details, product ID, payment information
Process: Validate customer and product → Check stock → Confirm order → Process payment
Output: Order confirmation number, receipt
Feedback: Success/failure message displayed to customer
KPIs: Order success rate, average order processing time, payment failure rate

Function Name: Process Payment
Input: Order ID, payment details
Process: Verify payment information → Connect to payment gateway → Confirm transaction
Output: Payment approved or rejected
Feedback: Payment confirmation or failure notification
KPIs: Payment success rate, transaction processing time, failed transactions %

Function Name: Cancel Order
Input: Order ID, reason for cancellation
Process: Verify eligibility → Cancel order → Notify warehouse and payment system
Output: Cancellation confirmation
Feedback: Email notification sent to customer
KPIs: Cancellation success rate, refund processing time, customer satisfaction

Function Name: Auto Renew Subscription
Input: User ID, subscription expiry date, payment details
Process: Check subscription status → Process payment automatically → Update subscription in system
Output: Updated subscription validity, renewal confirmation
Feedback: Email/SMS notification to user confirming renewal
KPIs: Renewal success rate, payment failure rate, churn rate

Function Name: Handle Support Request
Input: Customer ID, issue description
Process: Create support ticket → Assign to agent → Track progress → Resolve issue
Output: Ticket number, resolution status
Feedback: Email notification to customer on ticket creation and resolution
KPIs: Ticket resolution time, customer satisfaction score, number of escalations
