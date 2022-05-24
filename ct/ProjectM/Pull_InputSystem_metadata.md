Type: ProjectM.Sequencer.Pull_InputSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.Pull_InputSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_InputJob

	Field: <>Pull_InputJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>Pull_InputJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02056B20
		Ram Offset 0x182057d20
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__0_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014D1EB0
		Ram Offset 0x1814d30b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboardData
			Type: Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>
			Default Value: 
		Parameter 1:
			Name: pullInput
			Type: ProjectM.Sequencer.Pull_Input
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x020568B0
		Ram Offset 0x182057ab0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForPull_InputJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02056C50
		Ram Offset 0x182057e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_Pull_InputJob_RunWithoutJobSystem_00001DD5$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02056860
		Ram Offset 0x182057a60
		Virtual Method Slot: 65535
