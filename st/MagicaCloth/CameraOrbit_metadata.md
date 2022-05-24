Type: MagicaCloth.CameraOrbit:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		MagicaCloth.CameraOrbit/MoveMode

	Field: cameraTransform
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: cameraTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: cameraTargetPos
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: cameraTargetOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x34
		Has Default: False

	Field: cameraDist
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: cameraPitch
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: cameraYaw
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: cameraDistHokanTime
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: cameraAngleHokanTime
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: cameraDistSpeed
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: cameraDistMax
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: cameraDistMin
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: cameraYawSpeed
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: cameraPitchSpeed
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: cameraMaxAngleSpeed
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: cameraPitchMax
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: cameraPitchMin
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: moveMode
		Type: MagicaCloth.CameraOrbit/MoveMode
		Offset in Defining Type: 0x74
		Has Default: False

	Field: moveSpeed
		Type: System.Single
		Offset in Defining Type: 0x78
		Has Default: False

	Field: setCameraDist
		Type: System.Single
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: setCameraPitch
		Type: System.Single
		Offset in Defining Type: 0x80
		Has Default: False

	Field: setCameraYaw
		Type: System.Single
		Offset in Defining Type: 0x84
		Has Default: False

	Field: cameraDistVelocity
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: cameraPitchVelocity
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: cameraYawVelocity
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095B40
		Ram Offset 0x182096740
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095740
		Ram Offset 0x182096340
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095490
		Ram Offset 0x182096090
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095480
		Ram Offset 0x182096080
		Virtual Method Slot: 65535

	Method: updateCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095CF0
		Ram Offset 0x1820968f0
		Virtual Method Slot: 65535

	Method: updatePitchYaw:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02096220
		Ram Offset 0x182096e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: UnityEngine.Vector2
			Default Value: 
	Method: updateOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02096040
		Ram Offset 0x182096c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: UnityEngine.Vector2
			Default Value: 
	Method: updateZoom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02096290
		Ram Offset 0x182096e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speed
			Type: System.Single
			Default Value: 
	Method: OnTouchMove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095980
		Ram Offset 0x182096580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: screenPos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: screenVelocity
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: cmVelocity
			Type: UnityEngine.Vector2
			Default Value: 
	Method: OnDoubleTouchMove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x020956D0
		Ram Offset 0x1820962d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: screenPos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: screenVelocity
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: cmVelocity
			Type: UnityEngine.Vector2
			Default Value: 
	Method: OnTouchPinch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02095A70
		Ram Offset 0x182096670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: speedscr
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: speedcm
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02095C80
		Ram Offset 0x182096880
		Virtual Method Slot: 65535
