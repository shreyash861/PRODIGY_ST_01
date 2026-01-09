# Task 01 – Manual Test Cases for Simple Calculator Application

## 📌 Objective
The objective of this task is to create detailed **manual test cases** for a simple calculator application. The calculator supports basic arithmetic operations such as addition, subtraction, multiplication, and division. The test cases focus on valid inputs, invalid inputs, edge cases, and operator precedence (BODMAS).

---

## 🧪 Application Under Test
**Simple Calculator Application**

---

## ✅ Scope of Testing
- Addition
- Subtraction
- Multiplication
- Division
- Positive and negative numbers
- Decimal values
- BODMAS rule
- Invalid inputs
- Error handling

---

## ⚙️ Assumptions / Preconditions
- Calculator application is launched successfully
- User can input numbers and operators
- Calculator supports integers, negative numbers, and decimals
- Calculator follows BODMAS rule
- Error messages are displayed for invalid operations

---

## 🧾 Test Cases

---

### **TC_CALC_001**
**Description:** Verify addition of two positive integers  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `5`
2. Press `+`
3. Enter `3`
4. Press `=`  
**Expected Result:** Result should be `8`

---

### **TC_CALC_002**
**Description:** Verify addition of a positive and a negative number  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `-4`
2. Press `+`
3. Enter `10`
4. Press `=`  
**Expected Result:** Result should be `6`

---

### **TC_CALC_003**
**Description:** Verify subtraction of two numbers  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `12`
2. Press `-`
3. Enter `5`
4. Press `=`  
**Expected Result:** Result should be `7`

---

### **TC_CALC_004**
**Description:** Verify multiplication of two positive numbers  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `6`
2. Press `×`
3. Enter `4`
4. Press `=`  
**Expected Result:** Result should be `24`

---

### **TC_CALC_005**
**Description:** Verify multiplication with decimal values  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `2.5`
2. Press `×`
3. Enter `4`
4. Press `=`  
**Expected Result:** Result should be `10`

---

### **TC_CALC_006**
**Description:** Verify division of two positive numbers  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `20`
2. Press `÷`
3. Enter `5`
4. Press `=`  
**Expected Result:** Result should be `4`

---

### **TC_CALC_007**
**Description:** Verify division by zero  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `10`
2. Press `÷`
3. Enter `0`
4. Press `=`  
**Expected Result:** Error message displayed (e.g., *Cannot divide by zero*)

---

### **TC_CALC_008**
**Description:** Verify calculation using negative numbers  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `-8`
2. Press `+`
3. Enter `-2`
4. Press `=`  
**Expected Result:** Result should be `-10`

---

### **TC_CALC_009**
**Description:** Verify BODMAS rule without brackets  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `5 + 2 × 3`
2. Press `=`  
**Expected Result:** Result should be `11`

---

### **TC_CALC_010**
**Description:** Verify calculation with brackets  
**Preconditions:** Calculator supports parentheses  
**Steps:**
1. Enter `(5 + 2) × 3`
2. Press `=`  
**Expected Result:** Result should be `21`

---

### **TC_CALC_011**
**Description:** Verify handling of non-numeric characters  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `A + 5`
2. Press `=`  
**Expected Result:** Input rejected or error message displayed

---

### **TC_CALC_012**
**Description:** Verify multiple operators entered consecutively  
**Preconditions:** Calculator is open  
**Steps:**
1. Enter `5`
2. Press `+`
3. Press `+`
4. Enter `3`
5. Press `=`  
**Expected Result:** Calculator prevents invalid input or displays error

---

### **TC_CALC_013**
**Description:** Verify behavior when no input is provided  
**Preconditions:** Calculator is open  
**Steps:**
1. Press `=` without entering any value  
**Expected Result:** No calculation performed or appropriate error shown

---

## 🏁 Conclusion
The above test cases ensure complete validation of the calculator application, including correct arithmetic operations, error handling, invalid input handling, and operator precedence.

---

## 📂 Submission Details
- **Task:** Task 01 – Software Testing Internship
- **Type:** Manual Testing
- **Format:** Markdown (`README.md`)
- **Tool Used:** GitHub

---

