Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ReporterUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ReportedUserId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Category
		Type: Epic.OnlineServices.Reports.PlayerReportsCategory
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Message
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_Context
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Method: set_ReporterUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5E2C0
		Ram Offset 0x182e5f4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_ReportedUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5E250
		Ram Offset 0x182e5f450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Category:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E10B80
		Ram Offset 0x180e11d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Reports.PlayerReportsCategory
			Default Value: 
	Method: set_Message:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5E1E0
		Ram Offset 0x182e5f3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Context:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5E170
		Ram Offset 0x182e5f370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5DF60
		Ram Offset 0x182e5f160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5E0E0
		Ram Offset 0x182e5f2e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5DEE0
		Ram Offset 0x182e5f0e0
		Virtual Method Slot: 5
