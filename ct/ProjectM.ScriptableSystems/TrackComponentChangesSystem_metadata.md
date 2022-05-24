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
		File Offset 0x02A5CC60
		Ram Offset 0x182a5de60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: RemoveTracking:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A5CC30
		Ram Offset 0x182a5de30
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A5BAF0
		Ram Offset 0x182a5ccf0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
