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
		File Offset 0x027BE200
		Ram Offset 0x1827bf400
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
		File Offset 0x027BE3E0
		Ram Offset 0x1827bf5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: icon
			Type: UnityEngine.Sprite
			Default Value: 
	Method: TryGetData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BE300
		Ram Offset 0x1827bf500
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
		File Offset 0x01D87460
		Ram Offset 0x181d88660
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
		File Offset 0x01D87310
		Ram Offset 0x181d88510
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
		File Offset 0x027BDCC0
		Ram Offset 0x1827beec0
		Virtual Method Slot: 65535

	Method: get_Icon:
		Accessibility: Public
		Return Type: UnityEngine.Sprite
		File Offset 0x027BE5A0
		Ram Offset 0x1827bf7a0
		Virtual Method Slot: 65535

	Method: set_Icon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BE6F0
		Ram Offset 0x1827bf8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Sprite
			Default Value: 
	Method: get_HasData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BE520
		Ram Offset 0x1827bf720
		Virtual Method Slot: 65535

	Method: set_HasData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BE670
		Ram Offset 0x1827bf870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Type:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027BE5E0
		Ram Offset 0x1827bf7e0
		Virtual Method Slot: 65535

	Method: set_Type:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BE740
		Ram Offset 0x1827bf940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Data:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x027BE4E0
		Ram Offset 0x1827bf6e0
		Virtual Method Slot: 65535

	Method: set_Data:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BE620
		Ram Offset 0x1827bf820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_IconConsumed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027BE560
		Ram Offset 0x1827bf760
		Virtual Method Slot: 65535

	Method: set_IconConsumed:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027BE6B0
		Ram Offset 0x1827bf8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: CreateAndSetInventoryDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BDE20
		Ram Offset 0x1827bf020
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
		File Offset 0x027BE010
		Ram Offset 0x1827bf210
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
		File Offset 0x027BDDE0
		Ram Offset 0x1827befe0
		Virtual Method Slot: 65535

	Method: ResetConsumeIcon:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027BE1C0
		Ram Offset 0x1827bf3c0
		Virtual Method Slot: 65535
