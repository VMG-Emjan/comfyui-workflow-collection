# AI Facial Expression Editor

A focused ComfyUI workflow for editing a subject's facial expression with a side-by-side comparison of the result.

## **Challenge**

Adjusting a portrait's expression without regenerating the whole face, and being able to inspect the change against the original.

## **Solution**

A compact four-node graph: `LoadImage` feeds an `ExpressionEditor` node that drives the expression change, and an rgthree `Image Comparer` shows the edited output next to the input for direct evaluation.

## **Outcome**

Delivered a minimal, reusable expression-editing workflow with built-in before/after comparison.

## **Stack**

ComfyUI, ExpressionEditor, rgthree Image Comparer

---

*Source workflow file: `Face Expressions.json`*
