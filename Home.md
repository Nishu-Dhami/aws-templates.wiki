# Namespace Mapping for Developers
The namespace mapping parameter appends the namespace to the path to find the template and nested templates so that it doesn't clash with the pipeline copy using the branch.
Developer should follow the below steps, to work with the namespace:
1. Decide a name for the namespace - functionality or developer's name
e.g. issue-88
2. Modify the local copy of the template and add the value to the namespace in mapping
         `"Namespace"         : { "Value" : "issue-88" }`
3. Go to the S3 path and add the namespace folder with the given name
e.g. lansa\templates\debug\paas\issue-88
4. Run the template, test your changes
5. Remove the namespace value back to empty before commit
        `"Namespace"         : {"Value" : ""}`