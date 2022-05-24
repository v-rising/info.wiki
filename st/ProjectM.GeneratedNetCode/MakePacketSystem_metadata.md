Type: ProjectM.Network.MakePacketSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob

	Field: _ConnectedUserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkProfiler
		Type: ProjectM.Network.NetworkProfilerSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrioritizeSystem
		Type: ProjectM.Network.PrioritizeSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F7D00
		Ram Offset 0x1812f8900
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F7E90
		Ram Offset 0x1812f8a90
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012F7ED0
		Ram Offset 0x1812f8ad0
		Virtual Method Slot: 13

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012F8610
		Ram Offset 0x1812f9210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: job
			Type: ProjectM.Network.MakePacketSystem/SerializeUserNetBufferJob/JobParams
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
