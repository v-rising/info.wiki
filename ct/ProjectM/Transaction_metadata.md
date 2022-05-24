Type: Epic.OnlineServices.Ecom.Transaction:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: TransactionCopyentitlementbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: TransactionGetentitlementscountApiLatest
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
	Method: CopyEntitlementByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DBD130
		Ram Offset 0x181dbe330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Ecom.TransactionCopyEntitlementByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outEntitlement
			Type: Epic.OnlineServices.Ecom.Entitlement
			Default Value: 
	Method: GetEntitlementsCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01DBD230
		Ram Offset 0x181dbe430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Ecom.TransactionGetEntitlementsCountOptions
			Default Value: 
	Method: GetTransactionId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x01DBD2E0
		Ram Offset 0x181dbe4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outBuffer
			Type: System.String
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3A0
		Ram Offset 0x181dbe5a0
		Virtual Method Slot: 65535
