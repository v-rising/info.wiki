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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddNotifyPermissionsUpdateReceived:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x049DBA80
		Ram Offset 0x1849dc680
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
		File Offset 0x049DBBE0
		Ram Offset 0x1849dc7e0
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
		File Offset 0x049DBCE0
		Ram Offset 0x1849dc8e0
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
		File Offset 0x049DBE20
		Ram Offset 0x1849dca20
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
		File Offset 0x049DBF00
		Ram Offset 0x1849dcb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.KWS.GetPermissionsCountOptions
			Default Value: 
	Method: QueryAgeGate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DC370
		Ram Offset 0x1849dcf70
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
		File Offset 0x049DC4B0
		Ram Offset 0x1849dd0b0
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
		File Offset 0x049DC5F0
		Ram Offset 0x1849dd1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inId
			Type: System.UInt64
			Default Value: 
	Method: RequestPermissions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DC660
		Ram Offset 0x1849dd260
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
		File Offset 0x049DC7A0
		Ram Offset 0x1849dd3a0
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
		File Offset 0x049DBFB0
		Ram Offset 0x1849dcbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnPermissionsUpdateReceivedCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049DC050
		Ram Offset 0x1849dcc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryAgeGateCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049DC0F0
		Ram Offset 0x1849dccf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnQueryPermissionsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049DC190
		Ram Offset 0x1849dcd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnRequestPermissionsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049DC230
		Ram Offset 0x1849dce30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateParentEmailCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x049DC2D0
		Ram Offset 0x1849dced0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 