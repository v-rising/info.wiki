Type: RootMotion.FinalIK.OffsetModifier:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.OffsetModifier/OffsetLimits
		RootMotion.FinalIK.OffsetModifier/<Initiate>d__8

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ik
		Type: RootMotion.FinalIK.FullBodyBipedIK
		Offset in Defining Type: 0x20
		Has Default: False

	Field: lastTime
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_deltaTime:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x03877850
		Ram Offset 0x183878450
		Virtual Method Slot: 65535

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03877BD0
		Ram Offset 0x1838787d0
		Virtual Method Slot: 5

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x03877960
		Ram Offset 0x183878560
		Virtual Method Slot: 65535

	Method: ModifyOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x038779D0
		Ram Offset 0x1838785d0
		Virtual Method Slot: 65535

	Method: ApplyLimits:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03877870
		Ram Offset 0x183878470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: limits
			Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits[]
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03877AB0
		Ram Offset 0x1838786b0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FAB8A0
		Ram Offset 0x180fac4a0
		Virtual Method Slot: 65535
