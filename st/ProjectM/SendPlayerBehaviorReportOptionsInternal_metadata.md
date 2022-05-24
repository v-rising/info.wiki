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
		File Offset 0x04BF7150
		Ram Offset 0x184bf7d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_ReportedUserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF70E0
		Ram Offset 0x184bf7ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.ProductUserId
			Default Value: 
	Method: set_Category:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DA210
		Ram Offset 0x1805dae10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Reports.PlayerReportsCategory
			Default Value: 
	Method: set_Message:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF7070
		Ram Offset 0x184bf7c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_Context:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF7000
		Ram Offset 0x184bf7c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF6DF0
		Ram Offset 0x184bf79f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF6F70
		Ram Offset 0x184bf7b70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BF6D70
		Ram Offset 0x184bf7970
		Virtual Method Slot: 5
