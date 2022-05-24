Type: ProjectM.StunDebug.StunDebug:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _DrawComponent
		Type: ProjectM.StunDebug.DebugDrawComponent
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _Camera
		Type: UnityEngine.Camera
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _Tracker
		Type: ProjectM.StunDebug.Tracker
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _Active
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDC630
		Ram Offset 0x180bdd230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_Active:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BDC530
		Ram Offset 0x180bdd130
		Virtual Method Slot: 65535

	Method: set_ShowAllTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDC720
		Ram Offset 0x180bdd320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_ShowAllTags:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BDC590
		Ram Offset 0x180bdd190
		Virtual Method Slot: 65535

	Method: SetTagActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDBDC0
		Ram Offset 0x180bdc9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
	Method: IsTagActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BDBC50
		Ram Offset 0x180bdc850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: GetTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x00BDBA80
		Ram Offset 0x180bdc680
		Virtual Method Slot: 65535

	Method: GetActiveTags:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.String>
		File Offset 0x00BDB5F0
		Ram Offset 0x180bdc1f0
		Virtual Method Slot: 65535

	Method: RegisterTag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDBD10
		Ram Offset 0x180bdc910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tag
			Type: System.String
			Default Value: 
	Method: GetDebugDrawComponent:
		Accessibility: Private
		Return Type: ProjectM.StunDebug.DebugDrawComponent
		File Offset 0x00BDB6B0
		Ram Offset 0x180bdc2b0
		Virtual Method Slot: 65535

	Method: GetTracker:
		Accessibility: Private
		Return Type: ProjectM.StunDebug.Tracker
		File Offset 0x00BDBB40
		Ram Offset 0x180bdc740
		Virtual Method Slot: 65535

	Method: GetRandomColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x00BDB990
		Ram Offset 0x180bdc590
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDC3E0
		Ram Offset 0x180bdcfe0
		Virtual Method Slot: 65535

	Method: TrackValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDC190
		Ram Offset 0x180bdcd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 
	Method: TrackPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDBE90
		Ram Offset 0x180bdca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: TrackPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDBF10
		Ram Offset 0x180bdcb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: timeVisible
			Type: System.Single
			Default Value: 
	Method: DrawVectorOnScreen:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDB370
		Ram Offset 0x180bdbf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
	Method: DrawVectorOnScreen:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDB3E0
		Ram Offset 0x180bdbfe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Single
			Default Value: 
	Method: DrawString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDB1F0
		Ram Offset 0x180bdbdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 3:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 0
		Parameter 4:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 5:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawStringOneShot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDAFE0
		Ram Offset 0x180bdbbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 3:
			Name: lifetime
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 0
		Parameter 5:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 6:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawStringOneShot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDAE20
		Ram Offset 0x180bdba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: velocity
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 4:
			Name: lifetime
			Type: System.Single
			Default Value: 1
		Parameter 5:
			Name: viewSpace
			Type: ProjectM.StunDebug.HudDrawer/ViewSpace
			Default Value: 0
		Parameter 6:
			Name: fontSize
			Type: System.Int32
			Default Value: 20
		Parameter 7:
			Name: pivot
			Type: System.Nullable`1<UnityEngine.Vector2>
			Default Value: 
	Method: DrawSphere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDACF0
		Ram Offset 0x180bdb8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawCube:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BDABB0
		Ram Offset 0x180bdb7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: center
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: scale
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
