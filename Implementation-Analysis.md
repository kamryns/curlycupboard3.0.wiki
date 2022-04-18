## Analysis: the csp.nighthawkcodingsociety.com implementation is for educational purposes.  It has some obvious flaws in its security.   Discuss some of the flaws that you see in its security as implemented.

<p align="center">
  <img 
    width="600"
    height="270"
    src="(https://user-images.githubusercontent.com/89220356/163754351-b11f48c1-ccc1-4c43-b6f2-3a5114882bcf.png)))">
</p>

The implementation has some security flaws in that it is not very realistic for actual use. In creating an account, you can use virtually any email account without verifying that it is the user's email instead of a random account. This can be a security risk if users don't remember what email they used to sign up or if they need the email to recover any account information. As well as this when logging in, you are allowed infinite attempts which could prove to be a very harmful security risk. Rather than this, if a system was created to verify the email being used to create the account you could help solidify who is logging into their account. As well as this, the unlimited attempts allowed in being able to enter account information can be a security risk since random people could use these tactics to access accounts that don't belong to them. Additionally, there isn't a way to recover the forgotten password information of a user. Due to this once account information is lost, it is lost forever and there wouldn't be a way for it to be recovered. 