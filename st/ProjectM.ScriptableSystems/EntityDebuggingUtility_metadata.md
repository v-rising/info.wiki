Type: ProjectM.EntityDebuggingUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: DumpEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0116CA80
		Ram Offset 0x18116d680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: fullDump
			Type: System.Boolean
			Default Value: 
	Method: PrintFields:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116D0E0
		Ram Offset 0x18116dce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: dataPtr
			Type: System.Byte*
			Default Value: 
		Parameter 3:
			Name: alreadyVisitedTypes
			Type: System.Collections.Generic.HashSet`1<System.Type>
			Default Value: 
		Parameter 4:
			Name: type
			Type: System.Type
			Default Value: 
	Method: AppendIndent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116C610
		Ram Offset 0x18116d210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: TrySpecialTypeHandling:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0116DF30
		Ram Offset 0x18116eb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: fieldPtr
			Type: System.Byte*
			Default Value: 
		Parameter 2:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: DumpBlobAsset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116C960
		Ram Offset 0x18116d560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: blobField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 3:
			Name: alreadyVisitedTypes
			Type: System.Collections.Generic.HashSet`1<System.Type>
			Default Value: 
		Parameter 4:
			Name: fieldPtr
			Type: System.Byte*
			Default Value: 
	Method: DumpBlobArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116C650
		Ram Offset 0x18116d250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indent
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 2:
			Name: blobArrayField
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 3:
			Name: alreadyVisitedTypes
			Type: System.Collections.Generic.HashSet`1<System.Type>
			Default Value: 
		Parameter 4:
			Name: blobArrayFieldPtr
			Type: System.Byte*
			Default Value: 
	Method: ReadField:
		Accessibility: Private
		Return Type: T
		File Offset 0x00704610
		Ram Offset 0x180705210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: field
			Type: System.Reflection.FieldInfo
			Default Value: 
		Parameter 1:
			Name: parentPtr
			Type: System.Byte*
			Default Value: 
	Method: PrintPrimitiveValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0116D830
		Ram Offset 0x18116e430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: fieldPtr
			Type: System.Byte*
			Default Value: 
	Method: Read:
		Accessibility: Private
		Return Type: T
		File Offset 0x00704650
		Ram Offset 0x180705250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPtr
			Type: System.Byte*
			Default Value: 