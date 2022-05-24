Type: Epic.OnlineServices.Ecom.ItemOwnership:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: <Id>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <OwnershipStatus>k__BackingField
		Type: Epic.OnlineServices.Ecom.OwnershipStatus
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Id:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: set_Id:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_OwnershipStatus:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Ecom.OwnershipStatus
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: set_OwnershipStatus:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Ecom.OwnershipStatus
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04ADB0C0
		Ram Offset 0x184adbcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Ecom.ItemOwnershipInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADB1C0
		Ram Offset 0x184adbdc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
