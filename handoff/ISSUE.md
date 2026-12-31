# Issue text (copy this into a new issue in your repository)

**Title:** Fixed service fee per booking

**What happens now:** A booking for 2 seats shows 240 rupees and a booking for 3 seats shows 360 rupees.

**What the contract says:** 100 rupees for each seat, plus one 20 rupee service fee for each booking.

**Done when:** `bash tests/check_fee.sh` passes and users can find a release that explains the correction.
