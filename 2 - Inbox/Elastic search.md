---
noteID: fc9842f5-9e08-49e3-b315-122c55b120e4
---

### **Precision**
- True positives : required and returned in search
- False positives : not required but returned in search
- true negatives : not required and not returned in search
- false negatives : required but not not returned in search
```
precision = true positives / (true positives + false positives)

recall = true positives / (true positives + false negatives)
```
**Precision** : What portion of the returned data is actually relevant

**Recall** : What portion of relevant data is being returned as search results.
- precision and recall are inversely related
-  
![[Pasted image 20250502082027.png]]

- precision and recall determine which documents are included in search results
- they don't determine which of the documents are more relevant compared to the othere
- This is determined by **ranking**
- **Score** 
	- decides how relevant a document is 
	- a score is computed for each document that is a hit.
	- *Factors determining score*
		- term frequency : 
			- how many times a term appears in a document.
			- if search term has high frequency in document, that doc is cosidered more relevant
			- 
		- inverse document frequency
			-  
	- 