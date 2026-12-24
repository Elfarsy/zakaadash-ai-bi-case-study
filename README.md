# ZakaaDash: AI Analytics for Teams Without Analysts

**How does someone who has never written SQL get an answer they can trust from their own data?**

> **About this repo.** I was Product Owner of [ZakaaDash](https://www.zakaadash.com/) at InnovaDigits (Oct 2024 to Nov 2025). The wireframes are low-fidelity sketches drawn for this case study with dummy data. They are not screenshots of the product, and no internal documents are included.

## At a glance

| | |
|---|---|
| **Domain** | Business intelligence and applied AI |
| **My role** | Product Owner |
| **Product** | Upload data, then get automatic preparation, model selection and visualizations |
| **Users** | Small and medium-sized organizations, with an Arabic-first experience |
| **What I did** | Product vision, backlog, cross-functional delivery, adoption tracking |
| **Integration** | Connected dashboards from 8 systems into one data ecosystem |

## 1. The problem

Many teams have data and still decide by feel. The usual tools assume someone who can model data, write queries and choose a chart. In a small company, that person often does not exist.

For Arabic-speaking teams there is a second barrier: the question is in Arabic, and the tool is not.

## 2. Users

| User | Job to be done | What stops them |
|---|---|---|
| Business owner | Know what changed and where to look | Waiting for someone to build a report |
| Operations manager | Follow a few numbers every week | Copying between spreadsheets |
| Analyst | Spend less time cleaning | Repeating the same preparation |

## 3. The journey

```mermaid
flowchart LR
    A[Connect] --> B[Prepare]
    B --> C[Ask]
    C --> D[Visualize]
    D --> E[Share and alert]
    C -. unclear question .-> C
```

### Step 1: Connect

![Low-fidelity wireframe of connecting a spreadsheet and checking the detected column types](wireframes/01-connect-data.svg)

### Step 2: Prepare

![Low-fidelity wireframe of cleaning suggestions with accept and skip buttons](wireframes/02-prepare-data.svg)

### Step 3: Ask

![Low-fidelity wireframe of an Arabic question answered with a sentence and a chart](wireframes/03-ask-a-question.svg)

### Step 4: Visualize and act

![Low-fidelity wireframe of a dashboard with a forecast range and an alert button](wireframes/04-dashboard.svg)

## 4. Decisions and trade-offs

The choices any product of this kind has to make, with the option I argue for.

| Question | Option I favor | Why | What it costs |
|---|---|---|---|
| Clean data automatically or ask? | Suggest, then let the user accept | A silent fix destroys trust when it is wrong | A few more clicks |
| Answer straight away or confirm first? | Answer, and show how the question was understood | Fast, and mistakes are easy to spot | More text on the screen |
| Show which model was selected? | Hide it by default, available in details | A business user needs the result and its limits | Analysts need an extra click |
| Show one forecast number or a range? | A range | One number looks like a promise | Harder to read at first |

## 5. When the AI is not sure

| Situation | What the user should see |
|---|---|
| The question has two meanings | Both, as a choice |
| There is not enough data to forecast | "Not enough history yet", with what is needed |
| A column was misread | The guess, and a way to correct it |
| No answer exists in the data | A plain "this data cannot answer that" |

**A tool that says "I do not know" earns the right to be believed the rest of the time.**

## 6. What I would measure

| Metric | Question it answers |
|---|---|
| Time from upload to first useful chart | Do people reach the value? |
| Share of answers the user edits or rejects | Is the AI understanding them? |
| Teams returning in week four | Is it a habit or a demo? |
| Alerts that lead to someone opening the data | Are we useful or noisy? |

No results are shown, because internal figures are not mine to publish.

## 7. What I would do differently

Test with messy files from the first week. Clean sample data makes every analytics product look finished.

More detail: [user stories](artifacts/user-stories.md)

---

<div dir="rtl">

**الملخص:** ناس كتير عندها داتا ولسه بتقرر بالإحساس. فكرة ذكاء داش إن أي حد يرفع ملفه ويسأل بالعربي وياخد إجابة يقدر يراجعها، من غير ما يكتب كود.

</div>

**Abdelrahman Elfarsy** · [GitHub](https://github.com/Elfarsy) · [LinkedIn](https://www.linkedin.com/in/elfarsyy/)
