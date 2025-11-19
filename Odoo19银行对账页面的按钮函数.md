Odoo19的银行对账页面进行了完全的重写，对账页面上有的功能按钮，在下面的js文件中定义

```
odoo/addons/account_accountant/static/src/components/bank_reconciliation/button_list/button_list.js


export class BankRecButtonList extends Component


    /**
     * Opens a dialog to search and select journal items to reconcile with the current bank statement line.
     */
    reconcileOnReconcileLine() {
```

比如说，reconcile按钮，会调用js的reconcileOnReconcileLine方法，最后调用了后端的`set_line_bank_statement_line`python方法

```
odoo/addons/account_accountant/models/account_bank_statement.py


    def set_line_bank_statement_line(self, move_lines_ids):
        """ Sets the specified move lines to the bank statement line and performs reconciliation.

            :param move_lines_ids: A list of IDs for the move lines to be added to the bank statement line.
        """
```