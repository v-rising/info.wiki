Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_LocalUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_RoomName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_TargetUserIds
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_TargetUserIdsCount
		Type: System.UInt32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_TargetUserIpAddresses
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_LocalUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED5A0
		Ram Offset 0x1828ee7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_RoomName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED610
		Ram Offset 0x1828ee810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_TargetUserIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED680
		Ram Offset 0x1828ee880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId[]
			Default Value: 
	Method: set_TargetUserIpAddresses:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED710
		Ram Offset 0x1828ee910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED460
		Ram Offset 0x1828ee660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED3D0
		Ram Offset 0x1828ee5d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028ED350
		Ram Offset 0x1828ee550
		Virtual Method Slot: 5
