Type: Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ICallbackInfo
		Epic.OnlineServices.ISettable

	Field: <ResultCode>k__BackingField
		Type: Epic.OnlineServices.Result
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ClientData>k__BackingField
		Type: System.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <ApplicationId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <ClientId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <ProductId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <SandboxId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <DeploymentId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <DisplayName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <IsExternalAccountInfoPresent>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <ExternalAccountIdType>k__BackingField
		Type: Epic.OnlineServices.ExternalAccountType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: <ExternalAccountId>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <ExternalAccountDisplayName>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <Platform>k__BackingField
		Type: System.String
		Offset in Defining Type: 0x68
		Has Default: False

	Method: get_ResultCode:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_ResultCode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Result
			Default Value: 
	Method: get_ClientData:
		Accessibility: Public
		Return Type: System.Object
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 4

	Method: set_ClientData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Object
			Default Value: 
	Method: get_ApplicationId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_ApplicationId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C75F50
		Ram Offset 0x180c77150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ClientId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: set_ClientId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81A80
		Ram Offset 0x180c82c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_SandboxId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: set_SandboxId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81BA0
		Ram Offset 0x180c82da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeploymentId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74620
		Ram Offset 0x180c75820
		Virtual Method Slot: 65535

	Method: set_DeploymentId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B80
		Ram Offset 0x180c82d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: set_DisplayName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C81B90
		Ram Offset 0x180c82d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsExternalAccountInfoPresent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FF4A20
		Ram Offset 0x180ff5c20
		Virtual Method Slot: 65535

	Method: set_IsExternalAccountInfoPresent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FF4BC0
		Ram Offset 0x180ff5dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ExternalAccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ExternalAccountType
		File Offset 0x00C76BA0
		Ram Offset 0x180c77da0
		Virtual Method Slot: 65535

	Method: set_ExternalAccountIdType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FF4A30
		Ram Offset 0x180ff5c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ExternalAccountType
			Default Value: 
	Method: get_ExternalAccountId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F20
		Ram Offset 0x180c73120
		Virtual Method Slot: 65535

	Method: set_ExternalAccountId:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82C60
		Ram Offset 0x180c83e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ExternalAccountDisplayName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: set_ExternalAccountDisplayName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C829B0
		Ram Offset 0x180c83bb0
		Virtual Method Slot: 65535

	Method: set_Platform:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C82870
		Ram Offset 0x180c83a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: GetResultCode:
		Accessibility: Public
		Return Type: System.Nullable`1<Epic.OnlineServices.Result>
		File Offset 0x026E10A0
		Ram Offset 0x1826e22a0
		Virtual Method Slot: 5

	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x026E19B0
		Ram Offset 0x1826e2bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfoInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E1140
		Ram Offset 0x1826e2340
		Virtual Method Slot: 6

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
