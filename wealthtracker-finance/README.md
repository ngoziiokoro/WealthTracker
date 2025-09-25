# WealthTracker Finance 💰

A comprehensive personal finance management system built with Clarity smart contracts that enables budgeting, expense tracking, savings goals, and financial achievement rewards. Perfect for individuals seeking to take control of their financial health through blockchain-based accountability and incentives.

## Overview

WealthTracker Finance creates a decentralized personal finance ecosystem where users can create monthly budgets, track expenses across multiple categories, set savings goals, and earn rewards for achieving financial milestones. The system provides transparency, accountability, and financial incentives for good money management habits.

## Features

- **📊 Monthly Budgeting**: Create detailed budgets with category-specific allocations
- **💸 Expense Tracking**: Log expenses across 7 different categories
- **🎯 Savings Goals**: Set and track progress toward financial targets
- **🏆 Achievement Rewards**: Earn STX rewards for meeting financial goals
- **📈 Performance Analytics**: Track budgeting streaks and savings progress
- **💰 Secure Deposits**: STX-based savings with smart contract security
- **⚠️ Budget Alerts**: Automatic prevention of budget overruns

## Smart Contract Architecture

### Core Components

1. **Budget Management**: Monthly budget creation and tracking
2. **Expense System**: Categorized expense logging and validation
3. **Savings Goals**: Long-term financial target management
4. **Achievement Engine**: Reward system for financial milestones
5. **Analytics Dashboard**: User performance and statistics tracking

### Expense Categories

- `CATEGORY-FOOD (1)`: Food and dining expenses
- `CATEGORY-TRANSPORT (2)`: Transportation costs
- `CATEGORY-ENTERTAINMENT (3)`: Entertainment and leisure
- `CATEGORY-UTILITIES (4)`: Bills and utilities
- `CATEGORY-HEALTHCARE (5)`: Medical expenses
- `CATEGORY-SHOPPING (6)`: Shopping and retail
- `CATEGORY-OTHER (7)`: Miscellaneous expenses

## Getting Started

### Prerequisites

- Clarinet for local development and testing
- Understanding of Clarity smart contract language
- Basic knowledge of personal finance principles

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-org/wealthtracker-finance
cd wealthtracker-finance
```

2. Initialize Clarinet project:
```bash
clarinet new wealthtracker-finance
cd wealthtracker-finance
```

3. Add the contract to your `Clarinet.toml`:
```toml
[contracts.budget-manager]
path = "contracts/budget-manager.clar"
```

### Deployment

1. Test the contract:
```bash
clarinet test
```

2. Deploy to testnet:
```bash
clarinet deploy --testnet
```

## Usage Guide

### 1. Deposit Funds for Savings

Start by depositing STX for savings goals and potential rewards:

```clarity
;; Deposit STX for savings goals
(contract-call? .budget-manager deposit u100000) ;; 100,000 microSTX
```

### 2. Create Monthly Budget

Set up your monthly budget with category allocations:

```clarity
(contract-call? .budget-manager create-budget 
  u50000    ;; total budget
  u15000    ;; food
  u8000     ;; transport
  u5000     ;; entertainment
  u12000    ;; utilities
  u3000     ;; healthcare
  u4000     ;; shopping
  u3000)    ;; other
```

### 3. Track Expenses

Log expenses as they occur:

```clarity
;; Add food expense
(contract-call? .budget-manager add-expense 
  u2500     ;; amount
  u1        ;; food category
  "Grocery shopping at local market")

;; Add transport expense
(contract-call? .budget-manager add-expense 
  u1200     ;; amount
  u2        ;; transport category
  "Monthly metro pass")
```

### 4. Create Savings Goals

Set financial targets to work toward:

```clarity
(contract-call? .budget-manager create-goal 
  "Emergency Fund"    ;; goal title
  u500000            ;; target amount (500,000 microSTX)
  u12)               ;; deadline (12 months)
```

### 5. Contribute to Goals

Make progress toward your savings targets:

```clarity
;; Contribute to savings goal
(contract-call? .budget-manager contribute-to-goal 
  u1        ;; goal ID
  u25000)   ;; contribution amount
```

### 6. Claim Achievement Rewards

Earn rewards when you complete savings goals:

```clarity
;; Claim reward for completed goal
(contract-call? .budget-manager claim-goal-reward u1)
```

### 7. Monitor Financial Health

Track your financial progress:

```clarity
;; Check current budget status
(contract-call? .budget-manager get-current-budget tx-sender)

;; Calculate remaining budget
(contract-call? .budget-manager calculate-budget-remaining tx-sender)

;; View savings goal progress
(contract-call? .budget-manager get-savings-goal u1)

;; Check achievement statistics
(contract-call? .budget-manager get-user-stats tx-sender)
```

## Configuration

### System Parameters

- **Minimum Budget Amount**: `1,000` microSTX
- **Minimum Goal Amount**: `5,000` microSTX
- **Achievement Bonus**: `500` microSTX per completed goal
- **Maximum Goal Duration**: `60 months` (5 years)
- **Budget Period**: `Monthly` (4,320 blocks ≈ 30 days)

### Time Calculations

- **Blocks per Month**: `4,320` blocks
- **Current Month**: Based on block height modulo 12
- **Current Year**: Starting from 2024 + elapsed years

## Financial Management Workflow

### Monthly Budgeting Cycle
1. **Create Budget** → Set monthly spending limits by category
2. **Track Expenses** → Log all spending in real-time
3. **Monitor Progress** → Check remaining budget throughout month
4. **Budget Protection** → Contract prevents overspending
5. **Performance Review** → Analyze spending patterns and achievements

### Savings Goal Journey
1. **Set Goals** → Define financial targets with deadlines
2. **Regular Contributions** → Add funds from deposits
3. **Progress Tracking** → Monitor advancement toward targets
4. **Goal Completion** → Achieve savings milestones
5. **Claim Rewards** → Earn achievement bonuses

### Achievement System
- **Goal Completion Bonus**: 500 microSTX per achieved goal
- **Streak Tracking**: Monitor consecutive successful months
- **Savings Milestones**: Track total amount saved over time
- **Performance Analytics**: Comprehensive financial health metrics

## Security Features

### Budget Protection
- **Overspend Prevention**: Contract blocks expenses exceeding budget
- **Category Limits**: Track spending against category allocations
- **Real-time Validation**: Immediate feedback on budget status

### Savings Security
- **Deposit Isolation**: User funds secured in contract
- **Goal-based Allocation**: Funds committed to specific targets
- **Controlled Withdrawals**: Structured access to saved funds
- **Achievement Verification**: Automated reward distribution

### Input Validation
- **Amount Validation**: Positive numbers only
- **Category Verification**: Valid expense categories required
- **Description Limits**: Reasonable text length constraints
- **Timeline Checks**: Valid deadlines and periods

## Error Handling

Comprehensive error management:

- `u100`: Unauthorized access to resources
- `u101`: Requested item not found
- `u102`: Invalid input parameters
- `u103`: Insufficient funds for operation
- `u104`: Budget limit exceeded
- `u105`: Financial goal not achieved
- `u106`: Resource already exists
- `u107`: Goal deadline has passed

## Personal Finance Use Cases

### Individual Financial Management
- Monthly household budgeting
- Expense categorization and tracking
- Emergency fund building
- Vacation savings planning

### Family Finance Coordination
- Shared budget management
- Child savings account goals
- Family expense tracking
- Financial education tools

### Financial Goal Achievement
- Home down payment savings
- Debt reduction tracking
- Retirement contribution goals
- Investment fund accumulation

## Testing

### Unit Tests

```clarity
;; Test budget creation
(define-test test-create-budget
  (let ((result (contract-call? .budget-manager create-budget 
                  u30000 u10000 u5000 u3000 u7000 u2000 u2000 u1000)))
    (unwrap! result false)))

;; Test expense tracking
(define-test test-add-expense
  (begin
    (unwrap! (contract-call? .budget-manager create-budget 
              u30000 u10000 u5000 u3000 u7000 u2000 u2000 u1000) false)
    (let ((expense-id (unwrap! (contract-call? .budget-manager add-expense 
                                 u2000 u1 "Test food expense") false)))
      (is-eq expense-id u1))))

;; Test savings goal
(define-test test-savings-goal
  (begin
    (unwrap! (contract-call? .budget-manager deposit u100000) false)
    (let ((goal-id (unwrap! (contract-call? .budget-manager create-goal 
                              "Test Goal" u50000 u6) false)))
      (unwrap! (contract-call? .budget-manager contribute-to-goal goal-id u25000) false))))
```

## Financial Privacy & Security

### Privacy Features
- Individual user data isolation
- Optional expense descriptions
- Personal goal setting
- Private achievement tracking

### Security Measures
- STX-based fund security
- Smart contract fund management
- Automated budget enforcement
- Protected savings allocation

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Roadmap

- [ ] Integration with external bank APIs
- [ ] Mobile app for expense logging
- [ ] Advanced analytics and reporting
- [ ] Social features for accountability partners
- [ ] Investment tracking capabilities
- [ ] Automated savings rules

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Personal finance management best practices
- Behavioral economics research
- Clarity language documentation
- Financial wellness community feedback

## Support

For questions and support:

- Create an issue in this repository
- Join our community Discord
- Check the documentation wiki

---

**Built with 💰 for financial empowerment**