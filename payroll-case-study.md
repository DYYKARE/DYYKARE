# Payroll review after a mid-month client change

Fictional case study. Employee E01 works for client A through 15 April and client B from 16 April. A payroll reviewer needs to see everyone assigned to the selected client during the month.

**Acceptance criteria.** Show the employee once for a client if any assignment day overlaps the selected month. Display only that client's assignment dates within the month. Count distinct employees in the company total.

| Test | Filter | Expected result |
| --- | --- | --- |
| Transfer month | April, A and B reviewed separately | E01 appears for A on 1–15 April and B on 16–30 April. Company headcount is 1. |
| Next month | May, A | E01 is absent. |
| Month boundary | Move the transfer date to 1 May and review April | Only A lists E01 in April. |

## Ay içinde müşteri değişikliğinde bordro kontrolü

Kurgusal örnek. E01 kodlu çalışan 15 Nisan dâhil A müşterisinde, 16 Nisan’dan itibaren B müşterisinde görev yapıyor. Bordro uzmanı, seçilen ayda ilgili müşteride çalışmış herkesi görebilmeli.

**Kabul kriterleri.** Görevlendirmenin en az bir günü seçilen aya denk geliyorsa çalışan müşteri listesinde bir kez görünür. Tarihler, o ay ve müşteride çalışılan aralıkla sınırlıdır. Şirketin toplam çalışan sayısında her kişi bir kez sayılır.

| Test | Filtre | Beklenen sonuç |
| --- | --- | --- |
| Geçiş ayı | Nisan, A ve B ayrı ayrı | E01, A’da 1–15 Nisan, B’de 16–30 Nisan için görünür. Şirket toplamı bir kişidir. |
| Sonraki ay | Mayıs, A | E01 listede yer almaz. |
| Ay sınırı | Geçişi 1 Mayıs’a alıp nisanı listele | Nisan için E01 yalnızca A’da görünür. |
