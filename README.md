# IMO ERA

Customer loyalty for small shops in Egypt. The code is private; this repo shows what the product does.

## How it works

- A shop gets one QR code per branch and prints it at the counter.
- A customer scans it with their phone and registers in the browser. Nothing to install.
- They get a loyalty card, and the shop sees who buys, how often, and when they last came in.
- The shop groups customers (new, birthday this month, not seen in a while) and sends them offers and coupons.
- Coupons carry conditions and single-use redemption, so a discount can't be reused.

## Stack

Next.js, Prisma and PostgreSQL. The interface is Arabic and built for how shops in Egypt work. Each shop's data is kept separate from every other shop's, and staff get roles: owner, manager, staff.

## My part

I planned the workflows and the data model, wrote the requirements the build followed, and tested the customer and shop flows end to end. Development is done with AI coding tools under my direction.

## Screenshots

The landing page:

![IMO ERA landing page](screenshots/landing.png)

What the shop gets:

![QR signup, customer database, coupons, isolation](screenshots/features.png)

Shop signup:

![Merchant signup form](screenshots/register.png)

## Contact

emam.hamdy.gaber@gmail.com
