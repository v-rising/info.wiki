Type: ProjectM.KnockbackResistanceSettings:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Nested Types:
		ProjectM.KnockbackResistanceSettings/KnockbackEntry

	Static Field: RESOURCES_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Settings/KnockbackResistanceSettings

	Static Field: ASSET_PATH
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Assets/Resources/Settings/KnockbackResistanceSettings.asset

	Field: KnockbackEntries
		Type: System.Collections.Generic.List`1<ProjectM.KnockbackResistanceSettings/KnockbackEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: TryGetKnockbackResistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02580950
		Ram Offset 0x182581b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: knockbackResistanceCategory
			Type: ProjectM.KnockbackResistanceCategory
			Default Value: 
		Parameter 1:
			Name: knockbackResistanceIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02580A30
		Ram Offset 0x182581c30
		Virtual Method Slot: 65535
