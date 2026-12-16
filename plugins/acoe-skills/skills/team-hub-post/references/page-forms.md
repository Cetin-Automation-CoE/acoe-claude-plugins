# Forms in a hosted page

How a hosted HTML page saves what readers fill in. The portal serves a script,
`/assets/page-forms.js`, that sends a marked form to the portal's API; the API
adds **one row per send** to a SharePoint list, with the reader's name and
e-mail from their portal sign-in. The page needs no URL, key or token, and
must not ask for a name: a typed one is only as good as what was typed.

## The form

```html
<html lang="cs">  <!-- cs = the script's messages in Czech, otherwise English -->
…
<form data-portal-form="workshop-feedback">
  <label>Jak užitečný byl workshop?
    <select name="useful" required>
      <option value="">— vyberte —</option><option>Velmi</option><option>Částečně</option>
    </select>
  </label>
  <fieldset>
    <legend>Co zachovat?</legend>
    <label><input type="checkbox" name="keep" value="Demo"> Demo</label>
    <label><input type="checkbox" name="keep" value="Cvičení"> Cvičení</label>
  </fieldset>
  <label>Cokoli dalšího? <textarea name="comment" maxlength="4000"></textarea></label>
  <button type="submit">Odeslat</button>
</form>
…
<script src="/assets/page-forms.js"></script>  <!-- once, last before </body> -->
```

| Part | Rule |
|---|---|
| `data-portal-form` | The form's name in the list: 1–80 letters, digits, `-`, `_`. Different for each form on the page; the same in every later version of the page. |
| `name` | On every control. One without a `name` is not sent. |
| `<label>` | Around the control or joined by `for`. Its text is the question in the list. |
| Checkboxes, radios | One `name` and a `value` each; one `<fieldset>` per group, whose `<legend>` is the question. |
| `<button type="submit">` | Nothing is saved until it is pressed. |
| The script line | Exactly that path, not inlined and not copied. It is the one exception to "fully self-contained". |

The script adds the "your name is saved" notice, the sending/saved/failed
messages, and the trip to sign-in when the session has expired. Write none of
these, and no `submit` handler that sends. After a successful send the form
locks until the page is reloaded; a second send is a second row.

**Limits for one send:** 100 fields, 4,000 characters a field, 48 KB in all.
File uploads and passwords are not sent.

## Inputs the page draws itself

Tables, filters and dropdowns built by the page's JavaScript usually sit
outside any form and are redrawn with `innerHTML`. Keep them as they are. Put
a small form **outside every element the page redraws**, and copy the values
into it on send:

```html
<form data-portal-form="project-review" id="send">
  <button type="submit">Odeslat moje rozhodnutí</button>
</form>
<script>
document.addEventListener('submit', function (e) {
  var form = e.target;
  if (form.id !== 'send') return;
  form.querySelectorAll('input[type=hidden]').forEach(function (x) { x.remove(); });
  var lines = { 'Uzavřít': [], 'Ponechat': [] };          // the page's own state:
  Object.keys(decisions).forEach(function (id) {           // { 'P-001': 'Uzavřít', … }
    if (lines[decisions[id]]) lines[decisions[id]].push(id);
  });
  Object.keys(lines).forEach(function (question) {
    var parts = [''];                                      // at most 4,000 characters a field
    lines[question].forEach(function (line) {
      if (parts[parts.length - 1].length + line.length > 3900) parts.push('');
      parts[parts.length - 1] += line + '\n';
    });
    parts.forEach(function (text, i) {
      if (!text) return;
      var field = document.createElement('input');
      field.type = 'hidden';
      field.name = question + (i ? ' ' + (i + 1) : '');    // the question in the list
      field.value = text.trim();
      form.appendChild(field);
    });
  });
  if (!form.querySelector('input[type=hidden]')) {         // nothing picked: send nothing
    e.preventDefault(); e.stopPropagation();
  }
}, true);                                                  // true: before page-forms.js reads the form
</script>
<script src="/assets/page-forms.js"></script>
```

Send ids people recognise (`P-001`), never a row's position: positions move
with the next version of the data.

## A page that uses the keyboard

A deck built with `cetin-html-slides` needs nothing here: its engine leaves a
form's keys and clicks alone, and its build adds the script line. **Any other
page that listens for keys on the whole document** would act on a space or a
letter typed into an answer. Keep the form's keys in the form:

```html
<script>
document.querySelectorAll('form[data-portal-form]').forEach(function (form) {
  form.addEventListener('keydown', function (e) { e.stopPropagation(); });
});
</script>
```

## What to tell the author

- **Where the answers are:** [Form Responses](https://czcetin.sharepoint.com/sites/AutomationCoETeamHub/Lists/Form_Responses)
  for LIVE, [[DEV] Form Responses](https://czcetin.sharepoint.com/sites/AutomationCoETeamHub/Lists/DEV_Form_Responses)
  for DEV. All pages share the list: filter `Page` by the page's slug
  (`zpetna-vazba-k-workshopu`). `Answers` is for reading, `AnswersJson` for
  Excel or Power Query.
- **Who sees them:** everyone with access to the Team Hub site, with the
  respondent's name. Not for anonymous surveys or sensitive questions — use
  Microsoft Forms for those.
- **It only collects.** The page does not show earlier or other people's
  answers. When someone sends twice, their newest row is the valid one.

## Check on DEV before LIVE

Sending works only from the published page, not from a local file or a
SharePoint preview. Publish to DEV, open the page and look under the form:

| What you see | What it means |
|---|---|
| A line saying your name is saved with the answers | The form is wired. Send one answer and find its row in [DEV] Form Responses. |
| No such line | The script line is missing, or this portal does not have page forms yet. **Do not press Send** (the browser would put the answers into the page's address) and do not publish to LIVE. If the line is in the file, tell the CoE. |
| "This form is not collecting answers yet." after sending | The portal has the script but no list behind it. Tell the CoE. |

LIVE is wired separately from DEV: look for the same line there too.
