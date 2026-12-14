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

   | Field | Value | Required |
   |---|---|---|
   | Payment Name | Fiuu | Yes |
   | Sef Alias | Leave blank | No |
   | Published | Yes | Yes |
   | Payment Description | Text shown to the buyer, or leave blank | No |
   | Payment Method | Fiuu - Leading Payment Gateway in Southeast Asia | Yes |
   | Shopper Group | Leave as default | No |
   | List Order | Leave as default | No |

9. Save, then fill the fields on the Configuration tab.

   | Field | Value | Required |
   |---|---|---|
   | Merchant ID | From the Fiuu merchant portal | Yes |
   | Verify Key | From the Fiuu merchant portal | Yes |
   | Secret Key | From the Fiuu merchant portal | Yes |
   | Enable Extended Vcode | Tick if multi-currency channels are enabled in your Fiuu merchant profile | No |
   | Account Type | **Sandbox** for testing, **Production** for live payments | Yes |
   | Order Status for Approved Payments | Confirmed (default) | No |
   | Transaction declined | Cancelled (default) | No |
   | Transaction held for review | Pending (default) | No |
   | Minimum Amount | 1.01 (default) | No |
   | Maximum Amount | 50000.00 (default) | No |

10. Save the configuration and test with our sandbox account.

11. Login into Fiuu Merchant Portal and set Callback URL <br><br>
CallbackURL:
```
http://shoppingcarturl/index.php?option=com_virtuemart&view=pluginresponse&task=pluginresponsereceived
```
  
*Replace `shoppingcarturl` with your shoppingcart domain 