import mysql.connector
class train_trip:
    def __init__(self,train_id,trip_id,trip_date,source,destination,arrival_time,departure_time,fare):
        self.train_id =train_id
        self.trip_id =trip_id
        self.trip_date = trip_date
        self.source=source
        self.destination=destination
        self.arrival_time=arrival_time
        self.departure_time=departure_time
        self.fare=fare

    def Addtrain_information(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

        #db = MySQLdb.connect("localhost", "root", "", "mvc")
        cursor = db.cursor()
        sql = "INSERT INTO train_trip(train_id,trip_id,trip_date,source,destination,arrival_time,departure_time,fare) VALUES(" + self.train_id +",'"+ self.trip_id + "','" + (self.trip_date) + "','"+ self.source+ "','"+ self.destination+ "','"+ self.arrival_time + "','"+ self.departure_time + "')"
        try:
            cursor.execute(sql)
            db.commit()
            return 1
        except:
            raise
            db.rollback()
            return 0

        db.close()

    def Showtrain_trip(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

            # prepare a cursor object using cursor() method
        cursor = db.cursor()

            # Prepare SQL query to INSERT a record into the database.
        sql = "SELECT * FROM train_trip"

        try:
                # Execute the SQL command
            cursor.execute(sql)
                # Fetch all the rows in a list of lists.
            results = cursor.fetchall()
                #            print results
            for row in results:
                train_id = row[0]
                trip_id = row[1]
                trip_date = row[2]
                source=row[3]
                destination=row[4]
                arrival_time=row[5]
                departure_time=row[6]
                fare=row[7]

                print("\ntrain_id=%d, trip_id=%s, trip_date=%s,source=%s,destination=%s,arrival_time=%s,departure_time=%s,fare=%s\n" % (train_id, trip_id,trip_date,source,destination,arrival_time,departure_time,fare))
        except:
            print("Error: unable to fecth data")

            # disconnect from server
            db.close()

    def Updatetrain_trip(self):
        db = mysql.connector.connect(user='root', password='root', host='127.0.0.1', port='3306',database='online_train_ticket_booking')
        cursor = db.cursor()
        sql = "Updatetrain_trip set trip_id='" +(self.trip_id)+ "',trip_date='"+(self.trip_date)+"' ,source='" +str(self.source) +"',destination='" +str(self.destination)+"',arrival_time='" +str(self.arrival_time) +"',departure_time='" +str(self.departure_time) +"',fare='"+str(self.fare)+"'where train_id='" +(self.train_id)+"'"
        try:
            cursor.execute(sql)
            db.commit()
        except:
            raise
            db.rollback()

    def Deletetrain_trip(self):
        db = mysql.connector.connect(user='root', password='root', host='127.0.0.1', port='3306',database='online_train_ticket_booking')
        cursor = db.cursor()
        sql = "Delete from train_trip where train_id=train_id='" +(self.train_id)+"'"
        try:
            cursor.execute(sql)
            db.commit()
        except:
            raise
            db.rollback()

            db.close()

        db.close()

