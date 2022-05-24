Type: ProjectM.WorldTypeConfig:
	Base Class: 
		System.Object

	Interfaces:

	Field: _AdditionalSystems
		Type: System.Collections.Generic.HashSet`1<System.Type>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _ExcludedSystems
		Type: System.Collections.Generic.HashSet`1<System.Type>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DisabledSystems
		Type: System.Collections.Generic.HashSet`1<System.Type>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_RequireExplicitSpawnInWorldDeclaration:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: get_AdditionalSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: get_ExcludedSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: get_DisabledSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: IncludeInternalSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFA120
		Ram Offset 0x181cfb320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: ExcludeInternalSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF9F30
		Ram Offset 0x181cfb130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: DisableInternalSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF9D40
		Ram Offset 0x181cfaf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: typeName
			Type: System.String
			Default Value: 
	Method: IncludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0359DF60
		Ram Offset 0x18359f160
		Virtual Method Slot: 65535

	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0359DEE0
		Ram Offset 0x18359f0e0
		Virtual Method Slot: 65535

	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0359DE60
		Ram Offset 0x18359f060
		Virtual Method Slot: 65535

	Method: IncludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFA280
		Ram Offset 0x181cfb480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF9F70
		Ram Offset 0x181cfb170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF9D80
		Ram Offset 0x181cfaf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: IncludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFA160
		Ram Offset 0x181cfb360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CFA000
		Ram Offset 0x181cfb200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CF9E10
		Ram Offset 0x181cfb010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: TryFindType:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x01CFA310
		Ram Offset 0x181cfb510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: assembly
			Type: System.Reflection.Assembly
			Default Value: 
		Parameter 1:
			Name: typeName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: System.Type
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01CFA960
		Ram Offset 0x181cfbb60
		Virtual Method Slot: 65535
