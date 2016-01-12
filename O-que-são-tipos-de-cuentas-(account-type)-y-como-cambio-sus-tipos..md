O que são tipos de cuentas (account type) y como cambio sus tipos.

Al utilizar el modulo Contabilidad (account) de Odoo, Existe o conceito de tipo de Cuentas, Que tipo de cuentas son usados para que?
El tipo de cuentas esta associado a la contabilidad, y permite agrupar las cuentas  de diferentes tipos ademas de permitir también definir como tratar las cuentas de cierres fiscales. También es usados para la generar los reportes.  

Es possible acessar los tipos de cuentas por el menu, necesitas tener asignado tu usuario como tecnico (technical) entrando em Configuraciones > Usuarios. y en la sección Usabilidade, marcar Caracteristicas tenicas. Salvar y recargar el sistema con un click en el logotipo de Odoo.

Para modificar entramos en el menu Contabilidad > Configuración > Cuentas > Tipos de Cuentas.

Los campos usados para definir un tipo de cuentas son:

**Tipo de Cuenta:** Nombre del tipo de Cuenta.

**Codigo:** codigo para el tipo de cuenta.

**Categoría Balance / PyG (Perdidas y Ganacias):** Esta Categoria determina en el reporte de Balance y el reporte de cuentas de perdida y ganacia donde se imprime la cuenta.


Account Type: the name of the account type.
Code: the code of the account type.
P&L / BS Category: this category determines where in the Balance Sheet and Profit and Loss reports the account will be printed. 
There are five types you can use: 

No type at all (/), 
Profit & Loss (Income account),
Profit & Loss (Expense account),
Balance Sheet (Asset account = active), 
Balance Sheet (Liability account = passive).
Deferral Method: this field indicates how and whether the account will be transferred at financial year closing.
None means that the account will not be transferred. Typically used for profit and loss accounts.
Balance means that the account balance will be transferred at year closing. Typically used for balance sheet accounts.
Detail means that every single entry will be transferred to the next financial year.
Unreconciled means that only unreconciled (outstanding) entries will be transferred to the next financial year. Typically used for centralisation accounts (accounts payable / accounts receivable).
Use the View type for accounts that make up the structure of the charts and have no account data inputs of their own.

The Entries Analysis reporting is based on account types, and displays debit, credit and balance per account type.

