Type: ProjectM.EntityDebuggingUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: DumpEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A4B7C0
		Ram Offset 0x182a4c9c0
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
		File Offset 0x02A4BE20
		Ram Offset 0x182a4d020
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
		File Offset 0x02A4B350
		Ram Offset 0x182a4c550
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
		File Offset 0x02A4CC70
		Ram Offset 0x182a4de70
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
		File Offset 0x02A4B6A0
		Ram Offset 0x182a4c8a0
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
		File Offset 0x02A4B390
		Ram Offset 0x182a4c590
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
		File Offset 0x01B873C0
		Ram Offset 0x181b885c0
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
		File Offset 0x02A4C570
		Ram Offset 0x182a4d770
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
		File Offset 0x00E13FD0
		Ram Offset 0x180e151d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dataPtr
			Type: System.Byte*
			Default Value: 