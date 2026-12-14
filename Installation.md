Installations

1. Clone this repository.
```
git clone https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_VirtueMart_Joomla.git
```

2. Copy the `molpay_joomla3.3_vm3/molpay` folder to your Joomla server. Skip this step if you cloned the repository on the server.

3. Login into joomla administration panel and navigate to Extensions -> Manage -> Install -> Install from Folder.

4. Enter the full path to the `molpay` folder and click Check and Install.

5. At Extensions -> Manage, find "Fiuu - Leading Payment Gateway in Southeast Asia" from the list and ensure the status is enable (color green).

6. Next, navigate to Components -> VirtueMart. Under shop sidebar menu, Click on the Payment Methods link.

7. Click "New" button at the configuration menu (beside "EDIT").

8. Please fill the required fields.  
  - Payment Name : Fiuu
  - Self alias : -empty-
  - Publish : Yes
  - Payment Description : -empty-
  - Payment Method : Fiuu - Leading Payment Gateway in Southeast Asia
  - Shopper Group : -ignore-
  - List Order : -ignore-  
  
9. On the configuration tab, fill the required fields.
  - Merchant ID
  - Verify Key
  - Secret Key
  - Account Type : Sandbox for testing, Production for live payments

10. Save the configuration and test with our sandbox account.

11. Login into Fiuu Merchant Portal and set Callback URL <br><br>
CallbackURL:
```
http://shoppingcarturl/index.php?option=com_virtuemart&view=pluginresponse&task=pluginresponsereceived
```
  
*Replace `shoppingcarturl` with your shoppingcart domain 