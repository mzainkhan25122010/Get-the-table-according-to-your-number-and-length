# Get-the-table-according-to-your-number-and-length

<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<style>

</style>

<body>


    <script>
        let num = + prompt('Enter your number for table');
        let length = + prompt('Enter your length number for table')
        for (i = 1; i <= length; i++) {
            document.write(num + ' X ' + i + ' = ' + i * num + '<br>')
        }
    </script>

</body>

</html>
