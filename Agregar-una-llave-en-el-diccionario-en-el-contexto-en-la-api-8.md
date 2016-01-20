El contexto ya no se puede cambiar facilmente como en la api de odoo de la versiones abajo de la 8.

    @api.multi
       def action_open_res_partner(self):
           ctx = dict(self._context)
           ctx.update({'default_name': self.nombre})
           res = {
               'domain': str([]),
               'name': 'res.partner.form',
               'view_type': 'form',
               'view_mode': 'form',
               'res_model': 'res.partner',
               'view_id': False,
               'type': 'ir.actions.act_window',
               'context': ctx,
           }
           return res