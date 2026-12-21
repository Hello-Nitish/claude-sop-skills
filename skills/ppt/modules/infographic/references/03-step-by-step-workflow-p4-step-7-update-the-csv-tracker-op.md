_Part 4 of section: Step-by-Step Workflow_

### Step 7: Update the CSV tracker (OPTIONAL)

This step is **optional** and only applies if you keep a content-planning CSV. It is **skipped by default**. Run it only when a tracker CSV exists at `config.json` field `trackerCsv` (no default, so absent means skip).

If you use one, the expected columns are `name,generated,rank,instagram,linkedin,youtube`. Update the row for the topic (fuzzy match on `name`, e.g. "How Docker Works" matches "Docker") by setting `generated` to `yes`, appending a new row if none matches:

```bash
python3 -c "
import csv, os
csv_path = os.path.expanduser('<trackerCsv path>')
topic = '[TOPIC NAME]'  # e.g. 'How Docker Works'
rows = list(csv.DictReader(open(csv_path)))
found = False
for r in rows:
    if topic.lower() in r['name'].lower() or r['name'].lower() in topic.lower():
        r['generated'] = 'yes'
        found = True
        break
if not found:
    rows.append({'name': topic, 'generated': 'yes', 'rank': '8', 'instagram': 'false', 'linkedin': 'false', 'youtube': 'false'})
with open(csv_path, 'w', newline='') as f:
    w = csv.DictWriter(f, fieldnames=['name','generated','rank','instagram','linkedin','youtube'])
    w.writeheader()
    w.writerows(rows)
print(f'CSV updated: {topic} -> generated=yes')
"
```

### Step 8: Deliver

First confirm BOTH deliverables exist in the output folder: the final PNG and `caption.txt`. If `caption.txt` is missing, go back and do Step 6 now.

Then show the user the final branded PNG, paste the caption, and tell them the output directory path.

---
