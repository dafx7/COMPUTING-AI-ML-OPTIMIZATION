Task: create a new blog post on computinglab.tech from a Markdown file, matching the existing posts. Save it as a DRAFT only. Do not publish.

I am already logged in to the computinglab.tech admin panel and to GitHub in this browser. Never ask me for passwords or tokens, and never type any credential anywhere.

1. Read the source. Open
   https://github.com/dafx7/computing-ai-ml-optimization/blob/claude/hopeful-hawking-pzzn6p/blog/2026-12-pertemuan-5-neural-networks-part-2.md?plain=1
   The front matter at the top gives:
   - Title: Geser Sedikit, Hitung Mundur
   - Description/excerpt: the "description" line
   - Date: 2026-12-12
   The post body is everything after the "# ..." heading line (do not repeat the title inside the body).

2. Use the existing posts as the format reference. Open https://computinglab.tech/blog and open the Pertemuan 4 post ("Satu Hidden Unit, Satu Garis"), both on the site and in the admin editor. If it is not there, use the Pertemuan 3 post ("Lulus atau Tidak: Garis Lurus Tidak Cukup") instead. Copy its formatting choices: heading levels, how tables are made, how formulas in quote blocks look, links, category, tags and author. Use the same category, tags and author for the new post.

3. Create a new post in the admin panel and fill in the title, description/excerpt, date, category, tags and author.

4. Copy the body section by section, in order, keeping the text exactly as written. Do not rewrite, translate, shorten or "improve" anything. Keep the Unicode math symbols (σ, Σ, θ, η, ∂, ≈, ×, ·, ←, →, −, ², ₁, ₂, ₇, ₖ, ᵢ, ⱼ) and the decimal commas (0,5; 97,4%) and thousands dots (101.770) as they are.
   - "##" lines are section headings, at the same level the reference post uses.
   - Tables: rebuild every table with all its rows and columns. Bold cells stay bold.
   - Lines starting with ">" are the highlighted formulas; format them the way the reference post does.
   - Code: this post has 3 Python code blocks (between ```python and ```). Put each one in the editor's code block, keeping every line, the indentation and the comments exactly as written. Short code inside a sentence in backticks (for example `loss.backward()`, `dS @ W2`, `/ n`) stays as inline code.
   - Keep the bullet list in "Live coding: MNIST dari nol" and the numbered list in "Ringkasan" as lists.

5. Images. The post has 9 images, in this order:
   piksel-angka.png, fitur-tangan-vs-dipelajari.png, nudge.png, rantai-nudge.png, relu-gerbang.png, banyak-jalur.png, biaya-backprop.png, loss-mini-batch.png, prediksi-mnist.png.
   They are in the same branch under blog/img/, for example
   https://github.com/dafx7/computing-ai-ml-optimization/blob/claude/hopeful-hawking-pzzn6p/blog/img/piksel-angka.png
   At each "![...](img/....png)" line, insert the image with the text inside the square brackets as its alt text. If you cannot upload files yourself, stop at the first image, tell me which file to upload, wait for me to do it, then continue. Do the same for the featured image/thumbnail: thumbnail-pertemuan-5.png.

6. Save as draft. Then open the preview and check it against the source:
   - every section heading is present (there are 14, from "Data → input feature → model" to "Pekan depan"),
   - every table has the right number of rows (5 tables, with 4, 5, 4, 3 and 5 rows under the header),
   - all 3 code blocks show as code with their indentation intact,
   - all 9 images show,
   - the last line is the reading assignment "Bacaan untuk Pertemuan 6: UDL ... halaman 86 sampai 92."

7. Report back with the draft's preview link and anything that did not fit the editor. Do NOT press Publish. I will review and publish it myself.
