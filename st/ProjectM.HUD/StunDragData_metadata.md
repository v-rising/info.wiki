Type: ProjectM.UI.StunDragData:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: <Icon>k__BackingField
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: <HasData>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: <Type>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: <Data>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: <IconConsumed>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1A50
		Ram Offset 0x180fc2650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: viewIcon
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: data
			Type: System.Object
			Default Value: 
	Method: TryGetIcon:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FC1C30
		Ram Offset 0x180fc2830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: icon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: TryGetData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FC1B50
		Ram Offset 0x180fc2750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.String
			Default Value: 
	Method: TryGetData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033EB7A0
		Ram Offset 0x1833ec3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: T
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.String
			Default Value: 
	Method: TryGetDataAndType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033EB650
		Ram Offset 0x1833ec250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: T
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.String
			Default Value: 
	Method: ClearData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1510
		Ram Offset 0x180fc2110
		Virtual Method Slot: 65535

	Method: get_Icon:
		Accessibility: Public
		Return Type: UnityEngine.Sprite
		File Offset 0x00FC1DF0
		Ram Offset 0x180fc29f0
		Virtual Method Slot: 65535

	Method: set_Icon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC1F40
		Ram Offset 0x180fc2b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Sprite
			Default Value: 
	Method: get_HasData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FC1D70
		Ram Offset 0x180fc2970
		Virtual Method Slot: 65535

	Method: set_HasData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC1EC0
		Ram Offset 0x180fc2ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FC1E30
		Ram Offset 0x180fc2a30
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC1F90
		Ram Offset 0x180fc2b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00FC1D30
		Ram Offset 0x180fc2930
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC1E70
		Ram Offset 0x180fc2a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_IconConsumed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FC1DB0
		Ram Offset 0x180fc29b0
		Virtual Method Slot: 65535

	Method: set_IconConsumed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC1F00
		Ram Offset 0x180fc2b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: CreateAndSetInventoryDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1670
		Ram Offset 0x180fc2270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
	Method: CreateAndSetInventoryDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1860
		Ram Offset 0x180fc2460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: fromInventory
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 2:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
	Method: ConsumeIcon:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1630
		Ram Offset 0x180fc2230
		Virtual Method Slot: 65535

	Method: ResetConsumeIcon:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC1A10
		Ram Offset 0x180fc2610
		Virtual Method Slot: 65535
