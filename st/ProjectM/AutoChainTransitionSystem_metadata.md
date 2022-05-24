Type: ProjectM.AutoChainTransitionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AutoChainTransitionSystem/<>c__DisplayClass7_0
		ProjectM.AutoChainTransitionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: MaxEventsTriggeredPerFrame
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SpawnChainDebugEnabled
		Type: SingletonAccessor`1<ProjectM.SpawnChainDebugEnabled>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EventsWrittenPerFrame
		Type: Unity.Collections.NativeReference`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04942990
		Ram Offset 0x184943590
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04942A90
		Ram Offset 0x184943690
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04942B10
		Ram Offset 0x184943710
		Virtual Method Slot: 13

	Method: TryProgressAutoChainTransitionTarget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04942D70
		Ram Offset 0x184943970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: chainConstants
			Type: ProjectM.SpawnChainData/SpawnChainConstants
			Default Value: 
		Parameter 2:
			Name: chainInstance
			Type: ProjectM.SpawnChainData/SpawnChainInstance
			Default Value: 
		Parameter 3:
			Name: stopAtMainElement
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: skipNextLifetime
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: surplusLifeTime
			Type: System.Double
			Default Value: 
		Parameter 6:
			Name: transitionFromElementIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: resultingTargetElementIndex
			Type: System.Int32
			Default Value: 
		Parameter 8:
			Name: transitionWithId
			Type: ProjectM.SpawnChainData/TransitionId
			Default Value: 
		Parameter 9:
			Name: durationToPassForward
			Type: System.Double
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04942960
		Ram Offset 0x184943560
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04943080
		Ram Offset 0x184943c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 