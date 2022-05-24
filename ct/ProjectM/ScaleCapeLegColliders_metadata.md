Type: ScaleCapeLegColliders:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ScaleCapeLegColliders/ColliderSet

	Field: MasterSet
		Type: ScaleCapeLegColliders/ColliderSet
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SkinTightVariation
		Type: ScaleCapeLegColliders/ColliderSet
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SmallArmourVariation
		Type: ScaleCapeLegColliders/ColliderSet
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LargeArmourVariation
		Type: ScaleCapeLegColliders/ColliderSet
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SkirtsVariation
		Type: ScaleCapeLegColliders/ColliderSet
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _SizeSets
		Type: System.Collections.Generic.List`1<CapeColliderSizeSet>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _LastSizeSet
		Type: System.Int32
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E59EF0
		Ram Offset 0x182e5b0f0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E5A410
		Ram Offset 0x182e5b610
		Virtual Method Slot: 65535

	Method: TransferColliderSetSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E5A110
		Ram Offset 0x182e5b310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: master
			Type: ScaleCapeLegColliders/ColliderSet
			Default Value: 
		Parameter 1:
			Name: slave
			Type: ScaleCapeLegColliders/ColliderSet
			Default Value: 
	Method: TransferIndividualColliderSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02E5A230
		Ram Offset 0x182e5b430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: master
			Type: UnityEngine.CapsuleCollider
			Default Value: 
		Parameter 1:
			Name: slave
			Type: UnityEngine.CapsuleCollider
			Default Value: 
	Method: SetSize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E59FD0
		Ram Offset 0x182e5b1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: ReinitialzeSizeSets:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E59EF0
		Ram Offset 0x182e5b0f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5A7E0
		Ram Offset 0x182e5b9e0
		Virtual Method Slot: 65535
