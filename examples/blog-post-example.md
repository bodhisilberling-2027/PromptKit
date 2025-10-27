# Example: Using Blog Post Generator Prompt

## Step 1: Find the Prompt

Located in: `prompts/writing/blog-post-generator.yaml`

## Step 2: Read the Prompt Template

```yaml
name: Blog Post Generator
model: gpt-4o
category: writing
prompt: |
  You are an expert copywriter. Write a 1,200-word blog post about {{topic}}.
  Include an introduction, subheadings (H2 and H3), and a conclusion.
```

## Step 3: Fill in Variables

Variables to replace:
- `{{topic}}` → Your blog post topic

## Step 4: Use in ChatGPT/Claude/Gemini

### For ChatGPT:
1. Copy the prompt text
2. Replace `{{topic}}` with your actual topic
3. Paste into ChatGPT

**Example:**
```
You are an expert copywriter. Write a 1,200-word blog post about The Future of AI in Education.
Include an introduction, subheadings (H2 and H3), and a conclusion.
```

### For Claude:
Same process — just paste into Claude's interface.

### For Gemini:
Same process — works with Google's Gemini too.

## Expected Output

You'll get a professionally structured blog post with:
- Engaging introduction
- Well-organized sections with subheadings
- Conclusion with key takeaways
- SEO-friendly formatting

## Pro Tips

- Add more specific instructions: "Include statistics and examples"
- Specify style: "Write in a casual, conversational tone"
- Request word count: "Write 800 words" instead of 1,200

---

**More Examples Coming Soon!**

Each category has similar, ready-to-use templates.

