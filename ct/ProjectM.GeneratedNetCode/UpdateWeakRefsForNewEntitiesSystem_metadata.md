Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem/WeakRefUpdateJob

	Field: _ReceivePacketSystem
		Type: ProjectM.Network.ReceivePacketSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01EE35C0
		Ram Offset 0x181ee47c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01EE3660
		Ram Offset 0x181ee4860
		Virtual Method Slot: 13

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EE38D0
		Ram Offset 0x181ee4ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem/WeakRefUpdateJob/JobParams
			Default Value: 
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
