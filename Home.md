Welcome to the rentalMovie wiki!

## Multiline assertion

To assert a multiline value use the following : 

    import static org.hamcrest.CoreMatchers.containsString;
    import static org.junit.Assert.assertThat;  
    ...      
    assertThat(result, containsString("Rental Record for CUST_TWO\n" +
                "\tMOVIE_TWO\t3.0\n" +
                "Amount owed is 3.0\n" +
                "You earned 1 frequent renter points"));

## Remove ignored files

    git rm -r --cached .
    git status
    git add .
    git commit -am "Remove ignored files"
    git push