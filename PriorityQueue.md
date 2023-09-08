# Description

This is a template class which is essentially a list that inserts items and sorts it after insertion.  The least item (using the < operator) is at the top of the queue.

# Private Properties

|Name |Type |Description |
|:---|:---|:---|
|queue |List< T > |The list of objects that is accessed when using the priority queue. |

# Public Properties

|Name |Type |Description |
|:---|:---|:---|
|Count |int |Variable whose getter returns `queue.Count`. |

# Public Methods

|Name |Return Type |Description |
|:---|:---|:---|
|Pop()|void |Removes first object in queue. |
|Top() |T |Returns the item at the top of the queue. |
|Contains(T obj) |bool |Returns true if `obj` is in the queue. |
|Clear() |void |Clears all queue elements. |
|Empty() |bool |Returns true if empty. |
|GetList() |List< T > |Gets reference to the list, `queue`, which is backing the priority queue. |
|SetList(List< T > newList) |void |Copies passed list and sorts it. |

# Operators

|Name |Return Type |Description |
|:---|:---|:---|
|this[Vector3Int key] |T | This is not the most performant, but it allows you to access elements in the priority queue by a Vector3Int index. |