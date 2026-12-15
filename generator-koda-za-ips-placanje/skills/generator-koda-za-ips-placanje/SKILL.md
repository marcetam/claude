---
name: generator-koda-za-ips-placanje
description: Generate a scannable NBS IPS payment QR code (Serbia) from a bill or payment slip (račun, uplatnica) shared as a PDF or screenshot, so it can be paid by scanning it in a mobile banking app. Use when the user shares a Serbian bill without a QR code or asks for an IPS QR code.
---

# Generator koda za IPS plaćanje

The user shares one or more Serbian bills (PDF or screenshot). For each bill,
produce a PNG with an NBS IPS "PR" QR code that Serbian mobile banking apps
can scan, so the user does not have to retype the payment details.

Reply in the user's language (usually Serbian).

## 1. Read the payment data from the bill

For each bill, find:

| Field | Where on the bill | Example |
|---|---|---|
| Payee account | "Tekući račun" / "Račun primaoca" | `265-1040310000497-22` |
| Payee name and address | "Primalac" | `Yettel d.o.o. Beograd, Omladinskih brigada 90, 11070 Beograd` |
| Amount | "Ukupno za plaćanje" / "Iznos" | `30.710,16` |
| Model | "Model" | `97` |
| Reference | "Poziv na broj" | `74-28722909-2610` |
| Payment code | "Šifra plaćanja" | `221` |
| Purpose | "Svrha uplate", or build one from the bill number | `Racun 202610/6.256735` |

- If the bill has no payment code, use `221` and tell the user it was assumed.
- If there is no reference, leave out the `RO` field.
- If a field is unreadable, ask the user. Never guess digits.

## 2. Build the payload

The payload is one line of text, fields separated by `|`, with no `|` at the end:

```
K:PR|V:01|C:1|R:<account>|N:<payee>|I:RSD<amount>|SF:<code>|S:<purpose>|RO:<model><reference>
```

Rules:
- **R** (account): exactly 18 digits with no dashes: bank code (3 digits),
  then the middle part left-padded with zeros to 13 digits, then the 2
  control digits. `265-1040310000497-22` → `265104031000049722`.
- **N** (payee): at most 70 characters.
- **I** (amount): currency code followed by the amount, with a comma as the
  decimal separator and no thousands separator. `30.710,16` → `RSD30710,16`.
- **SF** (payment code): 3 digits.
- **S** (purpose): at most 35 characters. Avoid the `|` character.
- **RO** (reference): the model, then the reference with dashes and spaces
  removed. A leading zero in the control digits must be kept:
  model 97, `06-28892816-2610` → `RO:9706288928162610`.
- Optional **P** (payer name and address, at most 70 characters) goes
  right before `SF`. Leave it out unless the user asks for it.
- Encode as UTF-8 (Serbian letters such as č, ć, š, ž, đ are allowed).

Full example:
```
K:PR|V:01|C:1|R:265104031000049722|N:Yettel d.o.o. Beograd, Omladinskih brigada 90, 11070 Beograd|I:RSD30710,16|SF:221|S:Racun 202610/6.256735|RO:9774287229092610
```

## 3. Validate before generating

These checks catch digits misread from the image. Compute them in code. Do not
try to work them out in your head.

- **Account:** the 18-digit number taken as an integer, mod 97, must equal 1.
- **Model 97 reference:** the first 2 digits are the control. Take the rest of
  the reference as a number, append `00`, and compute `98 - (that mod 97)`.
  Format the result as 2 digits. It must equal the control digits.
  Example: `74-28722909-2610` → `98 - (28722909261000 mod 97) = 74` ✓.
  Before computing, replace any letters with numbers (A=10 … Z=35).

If a check fails, look at the bill again. If the bill really has those digits,
tell the user which value does not pass the check and do not generate the
code. Never change digits just to make the check pass.

## 4. Generate and verify the QR image

Write a short script in your code environment (for example, the Python
`qrcode` package):
- error correction level **M**, border of 4 modules, PNG output
- file name from the payee, contract or bill number and period, for example
  `Yettel_6.256735_2026-10.png`

If a QR decoder is available (for example OpenCV's `cv2.wechat_qrcode_WeChatQRCode`
from `opencv-contrib-python`), decode the PNG and check that it matches the
payload exactly.

## 5. Deliver

Send the PNG to the user and list briefly what went into it: payee, account,
amount, model and reference, and the payment code (say if it was assumed). The
user should check these against the bill before confirming the payment in the app.
Always end with a one-line reminder (in the user's language) that the tool is used
at the user's own risk and the payment details must be checked in the banking app.

- If the due date ("Rok za plaćanje") has passed, mention it.
- For several bills, make one PNG per bill and give the total amount at the end.
