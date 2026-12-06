---
layout: page
title: Η μπλε τελεία
description: Μια συζήτηση για το κλίμα
img: assets/img/blue_dot.jpg
importance: 1
category: work
related_publications: true
---
### **Περιγραφή**
Το όριο του 1,5°C για την υπερθέρμανση του πλανήτη δεν είναι ένας αυθαίρετος ή πολιτικά καθορισμένος αριθμός, αλλά ένας επιστημονικός στόχος που προκύπτει από δεκαετίες έρευνας για τη σχέση μεταξύ της αύξησης της μέσης παγκόσμιας θερμοκρασίας και των επιπτώσεων στα οικοσυστήματα και στις ανθρώπινες κοινωνίες. Βασίζεται στη φυσική και στη χημεία των αερίων του θερμοκηπίου, καθώς και στο πόση υπερθέρμανση είναι πιθανό να προκαλέσει σοβαρές επιπτώσεις. Προφανώς, δεν υπάρχει κάποιο απότομο “κατώφλι” στον 1,5°C, η τιμή αυτή επιλέχθηκε ως ένα στρογ­γυλό, συμβολικό και επικοινωνιακά ισχυρό σημείο αναφοράς. Κάθε κλάσμα βαθμού Κελσίου έχει σημασία, αφού ακόμα και μικρές αυξήσεις της θερμοκρασίας οδηγούν σε ολοένα και πιο σοβαρές επιπτώσεις, με ιδιαίτερη επιδείνωση όσο πλησιάζουμε και ξεπερνάμε τον 1,5°C.

---

<div class="row justify-content-sm-left">
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/Blue_dot_poster A3.jpg" title="Μπλε τελεία - Poster" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-8 mt-3 mt-md-0">
Δεν υπάρχουν πια έρημοι. Δεν υπάρχουν 
πια νησιά. Αισθάνεσαι όμως την ανάγκη τους.
Για να καταλάβεις τον κόσμο, χρειάζεται
καμιά φορά να κοιτάξεις αλλού».
Αλμπέρ Καμύ, Το καλοκαίρι, 1954
        
Επιστημονική επιμελήτρια (peer review): Χριστίνα Αναγνωστοπούλου, Καθηγήτρια Κλιματολογίας στο Αριστοτέλειο Πανεπιστήμιο Θεσσαλονίκης. Η έρευνά της επικεντρώνεται στους τομείς της Συνοπτικής και Δυναμικής Κλιματολογίας, με πλούσια συνεισφορά στη διεθνή βιβλιογραφία για τους τύπους του καιρού, τις τηλεσυνδέσεις, τα κλιματικά μοντέλα και τα ακραία καιρικά φαινόμενα.
    </div>
</div>
<div class="caption">
    You can also have artistically styled 2/3 + 1/3 images, like these.
</div>

The code is simple.
Just wrap your images with `<div class="col-sm">` and place them inside `<div class="row">` (read more about the <a href="https://getbootstrap.com/docs/4.4/layout/grid/">Bootstrap Grid</a> system).
To make images responsive, add `img-fluid` class to each; for rounded corners and shadows use `rounded` and `z-depth-1` classes.
Here's the code for the last row of images above:

{% raw %}

```html
<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
```

{% endraw %}
