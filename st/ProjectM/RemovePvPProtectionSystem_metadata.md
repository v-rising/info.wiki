Type: ProjectM.Shared.Systems.RemovePvPProtectionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.RemovePvPProtectionSystem/<>c__DisplayClass1_0
		ProjectM.Shared.Systems.RemovePvPProtectionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_RemovePvPProtectionJob

	Field: _RemovePvPProtectionEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>RemovePvPProtectionJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>RemovePvPProtectionJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A02AA0
		Ram Offset 0x184a036a0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A028D0
		Ram Offset 0x184a034d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForRemovePvPProtectionJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04A02C60
		Ram Offset 0x184a03860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 