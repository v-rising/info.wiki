Type: ProjectM.Compatibility.PersistenceCompatibilityChecker:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Compatibility.PersistenceCompatibilityChecker/<>c__DisplayClass5_0`1
		ProjectM.Compatibility.PersistenceCompatibilityChecker/<>c__DisplayClass6_0`2
		ProjectM.Compatibility.PersistenceCompatibilityChecker/<>c__DisplayClass7_0`1

	Field: _ActiveObjects
		Type: System.Collections.Generic.Stack`1<System.Func`1<System.String>>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Result
		Type: ProjectM.Compatibility.PersistenceCompatibilityResult
		Offset in Defining Type: 0x18
		Has Default: False

	Method: GetResult:
		Accessibility: Public
		Return Type: ProjectM.Compatibility.PersistenceCompatibilityResult
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: CompatibilityIssue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6F080
		Ram Offset 0x184b6fc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: persistenceIssueType
			Type: ProjectM.Compatibility.PersistenceIssueType
			Default Value: 
		Parameter 1:
			Name: issue
			Type: System.String
			Default Value: 
	Method: CheckCanLoadFromSave:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F236D0
		Ram Offset 0x181f242d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loaderVersion
			Type: T
			Default Value: 
		Parameter 1:
			Name: saveVersion
			Type: T
			Default Value: 
	Method: CheckChildArrayCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F23CC0
		Ram Offset 0x181f248c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: children
			Type: TEntry[]
			Default Value: 
		Parameter 2:
			Name: otherChildren
			Type: TEntry[]
			Default Value: 
	Method: CheckChildDictionaryCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F25F20
		Ram Offset 0x181f26b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collectionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: thisCollection
			Type: System.Collections.Generic.Dictionary`2<TKey, TEntry>
			Default Value: 
		Parameter 2:
			Name: previousCollection
			Type: System.Collections.Generic.Dictionary`2<TKey, TEntry>
			Default Value: 
		Parameter 3:
			Name: removedEntriesIssueType
			Type: ProjectM.Compatibility.PersistenceIssueType
			Default Value: 
		Parameter 4:
			Name: addedEntriesIssueType
			Type: ProjectM.Compatibility.PersistenceIssueType
			Default Value: 
	Method: CheckHashSetCompatibility:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F27E80
		Ram Offset 0x181f28a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collectionName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: thisCollection
			Type: System.Collections.Generic.HashSet`1<TValue>
			Default Value: 
		Parameter 2:
			Name: previousCollection
			Type: System.Collections.Generic.HashSet`1<TValue>
			Default Value: 
		Parameter 3:
			Name: removedEntriesIssueType
			Type: ProjectM.Compatibility.PersistenceIssueType
			Default Value: 
		Parameter 4:
			Name: addedEntriesIssueType
			Type: ProjectM.Compatibility.PersistenceIssueType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6F310
		Ram Offset 0x184b6ff10
		Virtual Method Slot: 65535
