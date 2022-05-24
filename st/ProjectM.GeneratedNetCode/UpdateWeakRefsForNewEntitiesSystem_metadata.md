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
		File Offset 0x033FCD70
		Ram Offset 0x1833fd970
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x033FCE10
		Ram Offset 0x1833fda10
		Virtual Method Slot: 13

	Method: SetupJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033FD080
		Ram Offset 0x1833fdc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobParams
			Type: ProjectM.Network.UpdateWeakRefsForNewEntitiesSystem/WeakRefUpdateJob/JobParams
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
