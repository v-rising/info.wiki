Type: ProjectM.ScriptReference_Editor:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.ScriptReference_Editor/<>c

	Field: MethodName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TypeName
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.ScriptMethodReference
		File Offset 0x02EDC680
		Ram Offset 0x182edd880
		Virtual Method Slot: 65535

	Method: IsCompatible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EDCE50
		Ram Offset 0x182ede050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: expectedFunctionType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: methodInfo
			Type: System.Reflection.MethodInfo
			Default Value: 
	Method: ContentTest:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: UnityEngine.Component
			Default Value: 
		Parameter 1:
			Name: scriptReference
			Type: ProjectM.ScriptReference_Editor
			Default Value: 
		Parameter 2:
			Name: delegateType
			Type: System.Type
			Default Value: 
		Parameter 3:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: GetTypeName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02EDC830
		Ram Offset 0x182edda30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 