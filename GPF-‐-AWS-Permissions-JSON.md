`{`
	`"Version": "2012-10-17",`
	`"Statement": [`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"ecr:ListImages",`
				`"ecr:BatchDeleteImage"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"s3:GetObject",`
				`"s3:PutObject",`
				`"s3:DeleteObject",`
				`"s3:ListBucket"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"codebuild:StartBuild",`
				`"codebuild:BatchGetBuilds"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"cloudformation:CreateChangeSet",`
				`"cloudformation:ExecuteChangeSet",`
				`"cloudformation:DeleteChangeSet",`
				`"cloudformation:DescribeChangeSet",`
				`"cloudformation:DescribeStacks",`
				`"cloudformation:GetTemplateSummary",`
				`"cloudformation:DeleteStack"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"ecs:UpdateService",`
				`"ecs:ListTasks",`
				`"ecs:DescribeTasks"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": "ec2:DescribeNetworkInterfaces",`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"route53:ListHostedZones",`
				`"acm:ListCertificates",`
				`"sts:GetCallerIdentity"`
			`],`
			`"Resource": "*"`
		`},`
		`{`
			`"Effect": "Allow",`
			`"Action": [`
				`"iam:SimulatePrincipalPolicy",`
				`"iam:GetUser",`
				`"iam:GetPolicy",`
				`"iam:GetPolicyVersion"`
			`],`
			`"Resource": "*"`
		`}`
	`]`
`}`