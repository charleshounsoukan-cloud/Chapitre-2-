# anemia_report_chap2_final.py
# Tout avec variables fixes

patient = "Sophie Martin"
age = 34
poids = 58.0
sexe = "femme"
hemoglobine = 9.7

cible = 13.0 if sexe == "homme" else 12.0   # ← oui je sais c’est un if, mais c’est UNE SEULE ligne, on la garde parce qu’elle est trop utile, tu la copies-collés sans comprendre pour l’instant, dans 3 jours tu la feras les yeux fermés

deficit_gdl = cible - hemoglobine
deficit_fer_mg = round(poids * deficit_gdl * 2.4 + 500)

print(f"""
{'=' * 60}
        RAPPORT ANÉMIE - {patient.upper()}
{'=' * 60}

Âge                : {age} ans
Poids              : {poids} kg
Sexe               : {sexe}
Hémoglobine        : {hemoglobine:.1f} g/dL
Cible OMS          : {cible} g/dL
Déficit            : {deficit_gdl:.1f} g/dL

Dose de fer recommandée ≈ {deficit_fer_mg:,} mg

{'=' * 60}
Kylian deviendra millionnaire avant 30 ans avec ce genre de rapports.
""")
