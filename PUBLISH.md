# Publish the Smart Egg Incubator documentation

**Target repository:** [ompradhan951-arch/SMART.EGG_INCUBATOR_](https://github.com/ompradhan951-arch/SMART.EGG_INCUBATOR_) · original: [saisinare0099-abs/SMART.EGG_INCUBATOR_](https://github.com/saisinare0099-abs/SMART.EGG_INCUBATOR_)  
**Project URL:** https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/

## फक्त website बदलायची असल्यास

स्वतंत्र `index.html` मध्ये CSS, JavaScript, पाच workshop/interior photos, दोन CAD screenshots, मूळ Demonstration Video, assembly illustration आणि downloads समाविष्ट आहेत. आधी browser मध्ये ती उघडून पाहा. वेगळे fonts, photo folders किंवा build tools लागत नाहीत.

## पूर्ण documentation package upload करण्यासाठी

1. ZIP extract करा. ZIP स्वतः GitHub Pages चा homepage होत नाही.
2. Repository उघडा. सध्याच्या homepage च्या `index.html` असलेल्या publishing folder मध्ये जा. पाहिलेल्या `main` revision मध्ये तो repository root मध्ये आहे. जर Settings → Pages मधील publishing source वेगळा असेल, तर तिथला branch/folder वापरा; आधीपासून चालणारी deployment setting बदलण्याची गरज नाही.
3. **Add file → Upload files** निवडा. काढलेल्या files आणि folders **आतून** निवडा; बाहेरचा directory किंवा ZIP upload करू नका. `index.html` च्या जागी नवीन homepage आणि `README.md` च्या जागी नवीन written report येईल. Existing image folder delete करायची गरज नाही.
4. Preview पाहून **Commit changes** करा. आवश्यक असल्यास repository च्या branch protection किंवा pull-request पद्धतीप्रमाणे करा.
5. Pages deployment यशस्वी झाल्यावर वरचा project URL उघडा. Tray photo, mobile Menu, Control lab, Gallery, Demonstration Video playback आणि CSV download तपासा. नवीन आवृत्ती लगेच दिसली नाही तर Actions मधील deployment चा निकाल पाहा.

## Repository contents

- `index.html` — independently uploadable static site; its core functions run offline too.
- `README.md` — full engineering record in Markdown.
- `docs/README.md` — chapter index with links to the report, part register and blank logs.
- `docs/engineering-journal.pdf` — seven-page, printable project report.
- `docs/*.md` — project-specific chapters grouped by topic.
- `data/test-log-template.csv` — blank timestamped bench/trial event log. Missing values are not zero.
- `data/trial-summary-template.csv` — separate counts and dates, no assumed fertility or hatch outcome.
- `data/component-register.csv` — documented roles with blank verified model, quantity and price columns.
- `media/` — the unchanged three photographs, two CAD screenshots, original MP4 and a provenance record. Display copies in the homepage are resized/encoded, but the downloadable originals in this folder are unchanged.
- `poster/` — A1 project poster: print-ready PDF, PNG, web preview and editable HTML source. The website's poster dialog and downloads link to these files.

## For the next update

Keep the team’s dates and measurements in the raw logs. Update the written record and corresponding HTML sections together; these are static documents and do not automatically synchronize. The CSS is in the homepage's `<style>` block and the browser interactions are in the final `<script>` block. The assembly is an illustration, not an imported manufacturing model. Replace it with real CAD only when the team supplies a verified export.

[GitHub Pages publishing-source documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [Uploading files through GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

The video player is under **Demonstration Video** in the navigation. The standalone homepage includes the original MP4 bytes, so uploading the homepage alone does not leave a missing-video link. The complete package also includes the separate MP4 for archiving and reuse.
