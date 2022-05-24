Type: Lidgren.Network.NetFragmentationHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: WriteHeader:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x03987C80
		Ram Offset 0x183988880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: destination
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: group
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: totalBits
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: chunkByteSize
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: chunkNumber
			Type: System.Int32
			Default Value: 
	Method: ReadHeader:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x03987AE0
		Ram Offset 0x1839886e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: ptr
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: group
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: totalBits
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: chunkByteSize
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: chunkNumber
			Type: System.Int32
			Default Value: 
	Method: GetFragmentationHeaderSize:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x03987A60
		Ram Offset 0x183988660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: groupId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: totalBytes
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: chunkByteSize
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: numChunks
			Type: System.Int32
			Default Value: 
	Method: GetBestChunkSize:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x03987960
		Ram Offset 0x183988560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: totalBytes
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: mtu
			Type: System.Int32
			Default Value: 