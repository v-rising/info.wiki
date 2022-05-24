Type: ProjectM.TrackComponentChangesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.TrackComponentChangesSystem/Change
		ProjectM.TrackComponentChangesSystem/<>c

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TrackingEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LastRunSystemVersion
		Type: System.UInt32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _ComponentToTrack
		Type: System.Type
		Offset in Defining Type: 0x30
		Has Default: False

	Method: TrackComponentType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0117DF20
		Ram Offset 0x18117eb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: RemoveTracking:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0117DEF0
		Ram Offset 0x18117eaf0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0117CDB0
		Ram Offset 0x18117d9b0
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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
