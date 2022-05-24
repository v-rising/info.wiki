Type: Epic.OnlineServices.PageResultInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_StartIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Count
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_TotalCount
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_StartIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D2CE80
		Ram Offset 0x180d2e080
		Virtual Method Slot: 65535

	Method: set_StartIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D2CDF0
		Ram Offset 0x180d2dff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: set_Count:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_TotalCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CEA270
		Ram Offset 0x180ceb470
		Virtual Method Slot: 65535

	Method: set_TotalCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E129A0
		Ram Offset 0x180e13ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E0440
		Ram Offset 0x1826e1640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.PageResult
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AC1C90
		Ram Offset 0x182ac2e90
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5
