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
		File Offset 0x04BF2D80
		Ram Offset 0x184bf3980
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BF32A0
		Ram Offset 0x184bf3ea0
		Virtual Method Slot: 65535

	Method: TransferColliderSetSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04BF2FA0
		Ram Offset 0x184bf3ba0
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
		File Offset 0x04BF30C0
		Ram Offset 0x184bf3cc0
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
		File Offset 0x04BF2E60
		Ram Offset 0x184bf3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: ReinitialzeSizeSets:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF2D80
		Ram Offset 0x184bf3980
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF3670
		Ram Offset 0x184bf4270
		Virtual Method Slot: 65535
