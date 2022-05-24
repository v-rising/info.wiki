Type: Epic.OnlineServices.Presence.InfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_Status
		Type: Epic.OnlineServices.Presence.Status
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_UserId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ProductId
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ProductVersion
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_Platform
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Field: m_RichText
		Type: System.IntPtr
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_RecordsCount
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_Records
		Type: System.IntPtr
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_ProductName
		Type: System.IntPtr
		Offset in Defining Type: 0x40
		Has Default: False

	Method: get_Status:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.Status
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: set_Status:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.Status
			Default Value: 
	Method: get_UserId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0295F8B0
		Ram Offset 0x182960ab0
		Virtual Method Slot: 65535

	Method: set_UserId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295FBF0
		Ram Offset 0x182960df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_ProductId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295F660
		Ram Offset 0x182960860
		Virtual Method Slot: 65535

	Method: set_ProductId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295F9A0
		Ram Offset 0x182960ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_ProductVersion:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295F740
		Ram Offset 0x182960940
		Virtual Method Slot: 65535

	Method: set_ProductVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295FA80
		Ram Offset 0x182960c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Platform:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295F5F0
		Ram Offset 0x1829607f0
		Virtual Method Slot: 65535

	Method: set_Platform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295F930
		Ram Offset 0x182960b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_RichText:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295F840
		Ram Offset 0x182960a40
		Virtual Method Slot: 65535

	Method: set_RichText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295FB80
		Ram Offset 0x182960d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_Records:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Presence.DataRecord[]
		File Offset 0x0295F7B0
		Ram Offset 0x1829609b0
		Virtual Method Slot: 65535

	Method: set_Records:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295FAF0
		Ram Offset 0x182960cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Presence.DataRecord[]
			Default Value: 
	Method: get_ProductName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0295F6D0
		Ram Offset 0x1829608d0
		Virtual Method Slot: 65535

	Method: set_ProductName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295FA10
		Ram Offset 0x182960c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295F330
		Ram Offset 0x182960530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.Presence.Info
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295F560
		Ram Offset 0x182960760
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0295F290
		Ram Offset 0x182960490
		Virtual Method Slot: 5
