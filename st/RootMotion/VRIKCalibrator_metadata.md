Type: RootMotion.FinalIK.VRIKCalibrator:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.VRIKCalibrator/Settings
		RootMotion.FinalIK.VRIKCalibrator/CalibrationData

	Method: RecalibrateScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039FC3D0
		Ram Offset 0x1839fcfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ik
			Type: RootMotion.FinalIK.VRIK
			Default Value: 
		Parameter 1:
			Name: settings
			Type: RootMotion.FinalIK.VRIKCalibrator/Settings
			Default Value: 
	Method: Calibrate:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.VRIKCalibrator/CalibrationData
		File Offset 0x039F9C20
		Ram Offset 0x1839fa820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ik
			Type: RootMotion.FinalIK.VRIK
			Default Value: 
		Parameter 1:
			Name: settings
			Type: RootMotion.FinalIK.VRIKCalibrator/Settings
			Default Value: 
		Parameter 2:
			Name: headTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: bodyTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: leftHandTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 5:
			Name: rightHandTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 6:
			Name: leftFootTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 7:
			Name: rightFootTracker
			Type: UnityEngine.Transform
			Default Value: 
	Method: CalibrateLeg:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039F9370
		Ram Offset 0x1839f9f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: RootMotion.FinalIK.VRIKCalibrator/Settings
			Default Value: 
		Parameter 1:
			Name: tracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: leg
			Type: RootMotion.FinalIK.IKSolverVR/Leg
			Default Value: 
		Parameter 3:
			Name: lastBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: rootForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 5:
			Name: isLeft
			Type: System.Boolean
			Default Value: 
	Method: Calibrate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039FB630
		Ram Offset 0x1839fc230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ik
			Type: RootMotion.FinalIK.VRIK
			Default Value: 
		Parameter 1:
			Name: data
			Type: RootMotion.FinalIK.VRIKCalibrator/CalibrationData
			Default Value: 
		Parameter 2:
			Name: headTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: bodyTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: leftHandTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 5:
			Name: rightHandTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 6:
			Name: leftFootTracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 7:
			Name: rightFootTracker
			Type: UnityEngine.Transform
			Default Value: 
	Method: CalibrateLeg:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039F9100
		Ram Offset 0x1839f9d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: RootMotion.FinalIK.VRIKCalibrator/CalibrationData
			Default Value: 
		Parameter 1:
			Name: tracker
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: leg
			Type: RootMotion.FinalIK.IKSolverVR/Leg
			Default Value: 
		Parameter 3:
			Name: lastBone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: rootForward
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 5:
			Name: isLeft
			Type: System.Boolean
			Default Value: 