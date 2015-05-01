Reading files is a daunting task to some, so this should be a helpful tool for doing it yourself. This guide is going to assume you store your .auto files on a flash drive. Before we begin, make sure you are aware of how an .auto file works. Here's a sample .auto file:

`drive:100]intake:1]wait:2]intake:0]liftTo:bottom]liftTo:top]`

Let me explain this; there are two parts to each "command" in the file. Lets look at "drive:100]". "drive" is the name of the command. A ":" is an argument separator, saying that the next piece of data given is an argument for "drive". "100" is the argument. The "]" means end of command. In this case, the whole segment put together is "drive 100", meaning "drive 100 inches" to the robot.

Now that we understand how a .auto file works, lets use one in our robot.

	try {
        List<String[]> dataSource = new ArrayList<>();
		File file = new File("u/myAuto.auto");
		BufferedReader br = new BufferedReader(new FileReader(file));
		String line = br.readLine();
		if (line != null) {
			for (String s : line.split("]")) {
				dataSource.add(s.split(":"));
			}
		}
		br.close();
	} catch (FileNotFoundException e) {
		e.printStackTrace();
	} catch (IOException e) {
		e.printStackTrace();
	}

Lets run through what this code does. It opens a file (in this case, "myAuto.auto" on our flash drive) and reads the text within it. It then breaks up the commands into a list of arrays; each array is one command, and the array's data is the command's name and arguments.

Now we're going to use this data for our autonomous!

`protected void execute() {`

	if (!commands.isEmpty()) {
		String[] s = commands.get(0);
		if (s[0].equals("drive")) {
			Robot.drive.inchDrive(s[1]);
		} else if (s[0].equals("turn")) {
			Robot.drive.gyroTurn(Double.parseDouble(s[1]), false);
		} else if (s[0].equals("intake")) {
			Robot.intake.setMotors(Double.parseDouble(s[1]));
		} else if (s[0].equals("intakeI")) {
			Robot.intake.leftIntake.set(Double.parseDouble(s[1]));
			Robot.intake.rightIntake.set(Double.parseDouble(s[2]));
		} else if (s[0].equals("roller")) {
			Robot.intake.setRoller(Boolean.parseBoolean(s[1]))	
		} else if (s[0].equals("intakeArms")) {		
			Robot.intake.arms.set(Boolean.parseBoolean(s[1]));
		} else if (s[0].equals("lift")) {`
				Robot.lift.target = Robot.lift.stringToTarget(s[1]);		
		} else if (s[0].equals("liftWait")) {`
			Robot.lift.setTargetAndWait(Robot.lift.stringToTarget(s[1]));				
		}
		commands.remove(commands.get(0));
	}
}

This code loops whenever autonomous is running. One at a time, the robot reads a command, decides what it should do, does it, and then finishes the loop once that command is finished running. The autonomouses will keep doing this until it has run all the commands.
			