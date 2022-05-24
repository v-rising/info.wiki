Type: ProjectM.UI.EditableTileModelSequencesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.EditableTileModelSequencesSystem/EffectType
		ProjectM.UI.EditableTileModelSequencesSystem/CreateData
		ProjectM.UI.EditableTileModelSequencesSystem/DestroyData
		ProjectM.UI.EditableTileModelSequencesSystem/JobParams
		ProjectM.UI.EditableTileModelSequencesSystem/<>c__DisplayClass8_0
		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ToCreate
		Type: Unity.Collections.NativeQueue`1<ProjectM.UI.EditableTileModelSequencesSystem/CreateData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ToDestroy
		Type: Unity.Collections.NativeQueue`1<ProjectM.UI.EditableTileModelSequencesSystem/DestroyData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x58
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B7F940
		Ram Offset 0x182b80b40
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B7F9F0
		Ram Offset 0x182b80bf0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B7FA50
		Ram Offset 0x182b80c50
		Virtual Method Slot: 13

	Method: UpdateEditTarget:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7FE60
		Ram Offset 0x182b81060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: editableTileModel
			Type: ProjectM.EditableTileModel
			Default Value: 
		Parameter 2:
			Name: clientData
			Type: ProjectM.EditableTileModel_Client
			Default Value: 
		Parameter 3:
			Name: effectTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: isDismantling
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: isEditing
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: isHovered
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: isRepairing
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: jobParams
			Type: ProjectM.UI.EditableTileModelSequencesSystem/JobParams
			Default Value: 
	Method: EffectExists:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02B7F5D0
		Ram Offset 0x182b807d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceState
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 1:
			Name: jobParams
			Type: ProjectM.UI.EditableTileModelSequencesSystem/JobParams
			Default Value: 
	Method: DestroyEffect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7E930
		Ram Offset 0x182b7fb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sequenceState
			Type: ProjectM.SequenceState
			Default Value: 
	Method: DoStructuralChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7E960
		Ram Offset 0x182b7fb60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02B7F6D0
		Ram Offset 0x182b808d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02B7FCD0
		Ram Offset 0x182b80ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000064B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7F680
		Ram Offset 0x182b80880
		Virtual Method Slot: 65535
