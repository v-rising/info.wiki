Type: Lidgren.Network.NetFragmentationHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: WriteHeader:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x050BE0F0
		Ram Offset 0x1850bf2f0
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
		File Offset 0x050BDF50
		Ram Offset 0x1850bf150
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
		File Offset 0x050BDED0
		Ram Offset 0x1850bf0d0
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
		File Offset 0x050BDDD0
		Ram Offset 0x1850befd0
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