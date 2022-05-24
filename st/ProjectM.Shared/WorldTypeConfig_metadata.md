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
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: get_ExcludedSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: get_DisabledSystems:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: IncludeInternalSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792630
		Ram Offset 0x180793230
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
		File Offset 0x00792440
		Ram Offset 0x180793040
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
		File Offset 0x00792250
		Ram Offset 0x180792e50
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
		File Offset 0x01B08FA0
		Ram Offset 0x181b09ba0
		Virtual Method Slot: 65535

	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B08F20
		Ram Offset 0x181b09b20
		Virtual Method Slot: 65535

	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01B08EA0
		Ram Offset 0x181b09aa0
		Virtual Method Slot: 65535

	Method: IncludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792790
		Ram Offset 0x180793390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792480
		Ram Offset 0x180793080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792290
		Ram Offset 0x180792e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: typeStr
			Type: System.String
			Default Value: 
	Method: IncludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792670
		Ram Offset 0x180793270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: ExcludeSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792510
		Ram Offset 0x180793110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: DisableSystem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00792320
		Ram Offset 0x180792f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: TryFindType:
		Accessibility: Family
		Return Type: System.Boolean
		File Offset 0x00792820
		Ram Offset 0x180793420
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
		File Offset 0x00792E70
		Ram Offset 0x180793a70
		Virtual Method Slot: 65535
