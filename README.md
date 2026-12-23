# FinMan-Ai

# Personal Finance and Budget Management Agent

An AI chat agent built with **IBM watsonx Orchestrate** that helps users manage their money, plan budgets and work towards financial goals.

## Features

| Module | Description |
|---|---|
| Expense Management | Categorises the expenses entered by the user |
| Budget Management | Creates monthly budgets with category limits |
| Saving Advisor | Suggests ways to reduce unnecessary expenses |
| Investment Guidance | Explains investment options and their risks |
| Financial Goal Planner | Plans savings for a bike, laptop, education, etc. |
| Emergency Fund Planner | Recommends an emergency savings amount |
| Financial Health Analysis | Analyses income, expenses, savings and debt |
| AI Financial Assistant | Answers finance questions through chat |

## Technology Used

- IBM watsonx Orchestrate
- Agent style: ReAct

## How to Set Up

1. Log in to IBM Cloud and launch watsonx Orchestrate.
2. Create a new agent from scratch.
3. Add the name, description, welcome message and quick start prompts.
4. Set the agent style to ReAct.
5. Add the behavior instructions.
6. Reset the chat and test the agent.

## Sample Input

```
Monthly income: ₹40,000
Monthly expenses: ₹30,000
Current savings: ₹20,000
Goal: ₹90,000 emergency fund in 9 months
```

## Expected Output

- Monthly surplus of ₹10,000
- Required saving of about ₹7,778 per month
- A budget and saving suggestions

## Limitations

- Expenses are not stored permanently.
- No bank integration.
- Responses may contain errors, so verify important calculations.

## Future Scope

- Permanent expense tracking
- Bill and EMI reminders
- Spending charts and dashboard
- Regional language and voice support

## Disclaimer

This agent provides general financial information, not professional financial advice.
