# HTML_Work
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration Form</title>
    <style>
        body{
            font-family: Arial, sans-serif;
        }

        h2{
            text-align: center;
        }

        table{
            width: 650px;
            margin: auto;
            border-collapse: collapse;
        }

        td{
            border: 1px solid rgb(213, 22, 22);
            padding: 12px;
        }

        .label{
            width: 150px;
            text-align: right;
            font-weight: bold;
        }

        input, textarea, select{
            padding: 5px;
        }

        .btn{
            text-align: center;
        }
    </style>
</head>
<body>

<h2><font color="blue">Student Registration Form</font></h2>

<form>
<table>
    <tr>
        <td class="label"> <font color="green ">Student ID</font></td>
        <td><input type="text"></td>
    </tr>

    <tr>
        <td class="label"> <font color="purple ">First Name</font></td>
        <td><input type="text"></td>
    </tr>

    <tr>
        <td class="label"> <font color="orange ">Last Name</font></td>
        <td><input type="text"></td>
    </tr>

    <tr>
        <td class="label"> <font color="brown ">Gender</font></td>
        <td>
            <input type="radio" name="gender"> Male
            <input type="radio" name="gender"> Female
        </td>
    </tr>

    <tr>
        <td class="label"> <font color="black ">Date of Birth</font></td>
        <td><input type="date"></td>
    </tr>

    <tr>
        <td class="label"> <font color="gold ">Email</font></td>
        <td><input type="email"></td>
    </tr>

    <tr>
        <td class="label"> <font color="pink ">Phone</font></td>
        <td><input type="text"></td>
    </tr>

    <tr>
        <td class="label"> <font color="light gray ">Address</font></td>
        <td><textarea rows="4" cols="30"></textarea></td>
    </tr>

    <tr>
        <td class="label"> <font color="light blue ">Course</font></td>
        <td>
            <select>
                <option>Select Course</option>
                <option>Computer Science</option>
                <option>Business</option>
                <option>English</option>
            </select>
        </td>
    </tr>

    <tr>
        <td class="label"> <font color="gray ">Photo</font></td>
        <td><input type="file"></td>
    </tr>

    <tr>
        <td colspan="2" class="btn">
            <input type="submit" value="Save">
            <input type="reset" value="Clear">
        </td>
    </tr>
</table>
</form>

</body>
</html>
