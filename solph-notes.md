Bus: reiner Bilanzraum, keine Attribute

Komponenten: haben Attribute

Attribute sollen sowohl für Energie als auch für Stoffströme gelten?

Attribute für In- und Output

Leistung und Energie --> ein- und ausgehende Ströme --> obere und untere Grenzen (skalar oder array)
Leistung: ub_out, lb_out, ub_in, lb_in (ub: upper bound, lb: lower bound)
Energie: sum_out_max, sum_out_min, sum_in_max, sum_in_min

Attribute für Belastung (auch time array)

per energy:
belast_var_in
belast_var_out

per power:
belast_fix_in
belast_fix_out

in_max ?
out_max ?

Attribute für Invest

invest=False (default)
wenn invest=True --> add_out_limit

alles normiert?

Naming
