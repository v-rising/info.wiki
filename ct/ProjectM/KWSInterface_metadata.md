Type: Epic.OnlineServices.KWS.KWSInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: AddnotifypermissionsupdatereceivedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CopypermissionbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: CreateuserApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetpermissionbykeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetpermissionscountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MaxPermissionLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: MaxPermissions
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: PermissionstatusApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QueryagegateApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: QuerypermissionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: RequestpermissionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UpdateparentemailApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddNotifyPermissionsUpdateReceived:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x0243B900
		Ram Offset 0x18243cb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.AddNotifyPermissionsUpdateReceivedOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: notificationFn
			Type: Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallback
			Default Value: 
	Method: CopyPermissionByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0243BA60
		Ram Offset 0x18243cc60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.CopyPermissionByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outPermission
			Type: Epic.OnlineServices.KWS.PermissionStatus
			Default Value: 
	Method: CreateUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243BB60
		Ram Offset 0x18243cd60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.CreateUserOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnCreateUserCallback
			Default Value: 
	Method: GetPermissionByKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0243BCA0
		Ram Offset 0x18243cea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.GetPermissionByKeyOptions
			Default Value: 
		Parameter 1:
			Name: outPermission
			Type: Epic.OnlineServices.KWS.KWSPermissionStatus
			Default Value: 
	Method: GetPermissionsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0243BD80
		Ram Offset 0x18243cf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.GetPermissionsCountOptions
			Default Value: 
	Method: QueryAgeGate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C1F0
		Ram Offset 0x18243d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.QueryAgeGateOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnQueryAgeGateCallback
			Default Value: 
	Method: QueryPermissions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C330
		Ram Offset 0x18243d530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.QueryPermissionsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnQueryPermissionsCallback
			Default Value: 
	Method: RemoveNotifyPermissionsUpdateReceived:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C470
		Ram Offset 0x18243d670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RequestPermissions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C4E0
		Ram Offset 0x18243d6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.RequestPermissionsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnRequestPermissionsCallback
			Default Value: 
	Method: UpdateParentEmail:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243C620
		Ram Offset 0x18243d820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.UpdateParentEmailOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.KWS.OnUpdateParentEmailCallback
			Default Value: 
	Method: OnCreateUserCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243BE30
		Ram Offset 0x18243d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPermissionsUpdateReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243BED0
		Ram Offset 0x18243d0d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryAgeGateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243BF70
		Ram Offset 0x18243d170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPermissionsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243C010
		Ram Offset 0x18243d210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRequestPermissionsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243C0B0
		Ram Offset 0x18243d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateParentEmailCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0243C150
		Ram Offset 0x18243d350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 