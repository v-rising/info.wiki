Type: RootMotion.FinalIK.Grounder:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.Grounder/GrounderDelegate

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: solver
		Type: RootMotion.FinalIK.Grounding
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnPreGrounder
		Type: RootMotion.FinalIK.Grounder/GrounderDelegate
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnPostGrounder
		Type: RootMotion.FinalIK.Grounder/GrounderDelegate
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <initiated>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: ResetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: get_initiated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D7FCD0
		Ram Offset 0x180d80ed0
		Virtual Method Slot: 65535

	Method: set_initiated:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00E60D30
		Ram Offset 0x180e61f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetSpineOffsetTarget:
		Accessibility: Family
		Return Type: UnityEngine.Vector3
		File Offset 0x050D7CD0
		Ram Offset 0x1850d8ed0
		Virtual Method Slot: 65535

	Method: LogWarning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04FF5040
		Ram Offset 0x184ff6240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: GetLegSpineBendVector:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x050D7780
		Ram Offset 0x1850d8980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leg
			Type: RootMotion.FinalIK.Grounding/Leg
			Default Value: 
	Method: GetLegSpineTangent:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x050D7AF0
		Ram Offset 0x1850d8cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: leg
			Type: RootMotion.FinalIK.Grounding/Leg
			Default Value: 
	Method: OpenUserManual:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: OpenScriptReference:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050D7E10
		Ram Offset 0x1850d9010
		Virtual Method Slot: 65535
