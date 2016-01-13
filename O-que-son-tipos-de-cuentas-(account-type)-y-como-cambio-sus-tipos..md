O que son tipos de cuentas (account type) y como cambio sus tipos.

Al utilizar el modulo Contabilidad (account) de Odoo, Tenemos el concepto de tipo de Cuentas, Que tipo de cuentas son usados para que?
El tipo de cuentas esta associado a la contabilidad, y permite agrupar las cuentas  de diferentes tipos ademas de permitir también definir como tratar las cuentas de cierres fiscales. También es usados para la generar los reportes.  

Es possible acessar los tipos de cuentas por el menu, necesitas tener asignado tu usuario como tecnico (technical) entrando em Configuraciones > Usuarios. y en la sección Usabilidade, marcar Caracteristicas tenicas. Salvar y recargar el sistema con un click en el logotipo de Odoo.

Para modificar entramos en el menu Contabilidad > Configuración > Cuentas > Tipos de Cuentas.

Los campos usados para definir un tipo de cuentas son:

**Tipo de Cuenta:** Nombre del tipo de Cuenta.

**Codigo:** codigo para el tipo de cuenta.

**Categoría Balance / PyG (Perdidas y Ganacias):** Esta Categoria determina en el reporte de Balance y el reporte de cuentas de perdida y ganacia donde se imprime la cuenta.

Los tipos habilitados:

* Ninguno (/),
* Perdidas Y Ganancias (Cuentas de ingreso),
* Perdidas Y Ganancias (Cuentas de Gastos),
* Balance (Activo),
* Balance (Pasivo),

Metodo de cierre: Este campo indica como tratar las cuentas al cierre del año:

1. Ninguno => Esta cuenta no es tranferible al cierre contable, tipicamente utilizados en cuentas de Perdida Y Ganancias 
2. Saldo  => El saldo es tranferidos al proximo año fiscal.
3. Detalle => Todo el movimiento es pasado para el proximo año fiscal.
4. No Conciliado => Usados para cuentas sin concilaciones (pendientes), las entradas son tranferidas para el proximo año. Tipicamente usado para cuentas Centralizadoras (Cuentas por pagar / Cuentas por Recibir)


