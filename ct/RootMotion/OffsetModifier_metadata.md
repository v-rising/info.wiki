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
		File Offset 0x04FED540
		Ram Offset 0x184fee740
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
		File Offset 0x04FED8C0
		Ram Offset 0x184feeac0
		Virtual Method Slot: 5

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x04FED650
		Ram Offset 0x184fee850
		Virtual Method Slot: 65535

	Method: ModifyOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FED6C0
		Ram Offset 0x184fee8c0
		Virtual Method Slot: 65535

	Method: ApplyLimits:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04FED560
		Ram Offset 0x184fee760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: limits
			Type: RootMotion.FinalIK.OffsetModifier/OffsetLimits[]
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04FED7A0
		Ram Offset 0x184fee9a0
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DF08A0
		Ram Offset 0x181df1aa0
		Virtual Method Slot: 65535
