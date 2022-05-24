Type: Steamworks.InteropHelp:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Steamworks.InteropHelp/UTF8StringHandle

	Method: TestIfPlatformSupported:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: TestIfAvailableClient:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0FE00
		Ram Offset 0x184f11000
		Virtual Method Slot: 65535

	Method: TestIfAvailableGameServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0FEC0
		Ram Offset 0x184f110c0
		Virtual Method Slot: 65535

	Method: PtrToStringUTF8:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F0FCA0
		Ram Offset 0x184f10ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nativeUtf8
			Type: System.IntPtr
			Default Value: 
	Method: ByteArrayToStringUTF8:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F0FC10
		Ram Offset 0x184f10e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.Byte[]
			Default Value: 