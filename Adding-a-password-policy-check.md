# Adding a password policy check

By default Zimbra does NOT enforce a password policy when configured to use External Authentication such as Active Directory.

This means that Zimbra will allow a user to choose a password, that is NOT allowed in the policy of the active directory server. The request with the violating password is sent to the AD server, that will return an LDAP error and Zimbra will show the user `A network service error has occurred.` message.


As this is not very intuitive, one can patch the `changepass` jsp file to include some form validation, and prevent the most common errors users make when choosing a password. So this patch is for user convenience not security. The patch will hide the `Change password` button as long as the password does not meet the complexity requirement.

Open the file:

    /opt/zimbra/jetty-distribution-9.1.5.v20140505/webapps/zimbra/h/changepass

The below patch will verify the password is at least 8 characters long, and contains at least one lower, one upper, one number and one of `-_`. Change the code to suit your requirement. 

      $ diff -Naur changepass-orig changepass
      --- changepass-orig	2016-04-04 10:41:35.000000000 +0200
      +++ changepass	2016-04-04 10:48:29.000000000 +0200
      @@ -71,6 +71,54 @@
           <link rel="stylesheet" type="text/css" href="${cssurl}">
           <fmt:message key="favIconUrl" var="favIconUrl"/>
           <link rel="SHORTCUT ICON" href="<c:url value='${favIconUrl}'/>">
      +   <script type="text/javascript">
      +   function validateForm() {
      +      var password = document.getElementById('confirm').value;
      +      var newPassword = document.getElementById('newPassword').value;
      +      
      +      if (password !== newPassword)
      +      {
      +         document.getElementById('messageDiv').innerHTML = 'New passwords do not match';
      +         document.getElementById('submitBtn').style.display = "none";
      +         return;      
      +      }
      +      
      +      var regexp = /^[a-zA-Z0-9-_]+$/;
      +      if (password.search(regexp) == -1)
      +      {
      +         document.getElementById('messageDiv').innerHTML = 'Invalid character in password';
      +         document.getElementById('submitBtn').style.display = "none";
      +         return;
      +      }
      +
      +      var score = 0;
      +   
      +      if (password.match(/[0-9]/))
      +         score++;
      +      if (password.match(/[a-z]/))
      +         score++;
      +      if (password.match(/[A-Z]/))
      +         score++;
      +      if (password.match(/[-_]/))
      +         score++;
      +      if (password.length < 8)
      +      {
      +         score = 0;   
      +      }
      +      
      +      if(score < 4)
      +      {
      +         
      +         document.getElementById('messageDiv').innerHTML = 'Password does not meet criteria';
      +         document.getElementById('submitBtn').style.display = "none";
      +         return;
      +      }
      +      document.getElementById('messageDiv').innerHTML = '';
      +      document.getElementById('submitBtn').style.display = "block";
      +
      +   }
      +   </script>
      +
       </head>
       <body <c:if test="${successfullLogin ne 'true'}">
               onload="document.changePassForm.password.focus();"
      @@ -118,13 +166,13 @@
                                   <tr>
                                       <td class='zLoginLabelContainer'><label for="confirm"><fmt:message key="confirm"/>:</label></td>
                                       <td class='zLoginFieldContainer'>
      -                                    <input id="confirm" autocomplete="off" class='zLoginField' name='loginConfirmNewPassword' type='password' value="" maxlength="${domainInfo.webClientMaxInputBufferLength}"/>
      +                                    <input id="confirm" onkeyup="validateForm()" autocomplete="off" class='zLoginField' name='loginConfirmNewPassword' type='password' value="" maxlength="${domainInfo.webClientMaxInputBufferLength}"/>
                                       </td>
                                   </tr>
                                   <tr>
                                       <td></td>
      -                                <td><input type=submit class='zLoginButton'
      -                                                     value="<fmt:message key="changePassword"/>"/></td>
      +                                <td><input type=submit id="submitBtn" class='zLoginButton' style="display:none"
      +                                                     value="<fmt:message key="changePassword"/>"/><div id="messageDiv">Submit button appears after you<br> have chosen a correct password.</div></td>
                                   </tr>
                               </table>
                           </form>
      

You can also download the patch here:

* https://raw.githubusercontent.com/Zimbra-Community/ADPassword/master/patches/changepass