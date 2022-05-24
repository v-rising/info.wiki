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
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: CompatibilityIssue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ACE8C0
		Ram Offset 0x182acfac0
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
		File Offset 0x03C45840
		Ram Offset 0x183c46a40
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
		File Offset 0x03C45E30
		Ram Offset 0x183c47030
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
		File Offset 0x03C48090
		Ram Offset 0x183c49290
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
		File Offset 0x03C49FF0
		Ram Offset 0x183c4b1f0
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
		File Offset 0x02ACEB50
		Ram Offset 0x182acfd50
		Virtual Method Slot: 65535
