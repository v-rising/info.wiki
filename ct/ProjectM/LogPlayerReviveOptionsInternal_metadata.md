Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_RevivedPlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ReviverPlayerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: set_RevivedPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ReviverPlayerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010395A0
		Ram Offset 0x18103a7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021302E0
		Ram Offset 0x1821314e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF7030
		Ram Offset 0x182ef8230
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6FC0
		Ram Offset 0x182ef81c0
		Virtual Method Slot: 5
