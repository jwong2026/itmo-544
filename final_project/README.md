# After submission date have passed:
- Changed policies.py
    - I had to add resource wildcard for `"ses:VerifyEmailIdentity"` in their own block in order to get email verification working. 
    - By testing a completely different email address else than my student email address. 
    - According to the final project instruction, it says no wild card for resource but I will have to eat this because SES requires wildcard to get verification working. It seems SNS is a bit easier to work without requiring wildcard. This is my lesson learned on November 30th. 

- After changing policies.py, I had to ran several more times to ensure everything functions properly except test to get 2 failed because of the wildcard and other one.

- test_stack_with_moto.py
    - `assert len(advisor["Statement"]) == 3`, this line i changed from 3 to 4. 

- SLA.md
    - Created the SLA.md to show what I found information for SLAs and their terms. 

- After reading above, read WongJimmy_FinalProject.md