Installations

1. Download or clone this repository.

2. Copy [molpay_joomla2.5_vm.zip](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_VirtueMart_Joomla/raw/refs/heads/master/distribution/molpay_joomla2.5_vm2.zip) or [molpay_joomla3.3_vm3.zip](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_VirtueMart_Joomla/raw/refs/heads/master/distribution/molpay_joomla3.3_vm3.zip) from distribution folder.

3. Login into joomla administration panel and navigate to Extension -> Extension Manager.

4. At field Upload Package File, Upload and Install the [molpay_joomla2.5_vm.zip](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_VirtueMart_Joomla/raw/refs/heads/master/distribution/molpay_joomla2.5_vm2.zip) or [molpay_joomla3.3_vm3.zip](https://github.com/FiuuPayment/Shopping-Cart-Plugins-Fiuu_VirtueMart_Joomla/raw/refs/heads/master/distribution/molpay_joomla3.3_vm3.zip).

5. At the same page, click manage and find VMPAYMENT_MOLPAY from the list and ensure the status is enable (color green).

6. Next, navigate to Components -> VirtueMart. Under shop sidebar menu, Click on the Payment Methods link.

7. Click "New" button at the configuration menu (beside "EDIT").

8. Please fill the required fields.  
  - Payment Name : MOLPay
  - Self alias : -empty-
  - Publish : Yes
  - Payment Description : Malaysia Online Payment Gateway
  - Payment Method : VM Payment plugin MOLPay
  - Shopper Group : -ignore-
  - List Order : -ignore-  
  
9. On the configuration tab, fill the required fields.
  - MOLPay Merchant ID
  - MOLPay Verify Key

10. Save the configuration and test with our sandbox account.

11. Login into MOLPay Merchant Admin and set Callback URL <br><br>
CallbackURL:
```
http://shoppingcarturl/index.php?option=com_virtuemart&view=pluginresponse&task=pluginresponsereceived
```
  
*Replace `shoppingcarturl` with your shoppingcart domain 