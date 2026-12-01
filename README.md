package onlineexamination;
import javafx.application.Application;
import javafx.event.ActionEvent;
import javafx.event.EventHandler;
import javafx.geometry.HPos;
import javafx.geometry.Insets;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Alert;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.ListView;
import javafx.scene.control.Menu;
import javafx.scene.control.MenuBar;
import javafx.scene.control.MenuItem;
import javafx.scene.control.PasswordField;
import javafx.scene.control.TextField;
import javafx.scene.image.Image;
import javafx.scene.input.MouseEvent;
import javafx.scene.layout.Background;
import javafx.scene.layout.BackgroundImage;
import javafx.scene.layout.BackgroundPosition;
import javafx.scene.layout.BackgroundRepeat;
import javafx.scene.layout.BackgroundSize;
import javafx.scene.layout.BorderPane;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.HBox;
import javafx.scene.layout.Priority;
import javafx.scene.layout.Region;
import javafx.scene.layout.StackPane;
import javafx.scene.layout.TilePane;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;
public class OnlineExamination extends Application {
    @Override
    public void start(Stage stage) {
     stage.setTitle(" WELLCOME TO ONLINE EXAMINATION  SYSTEM");
     Label title=new Label("WELLCOME TO ONLINE EXAMINATION SYSTEM");
     title.setStyle("-fx-text-fill:Black;"+
                    "-fx-font-weight:bold");
     GridPane.setHalignment(title, HPos.CENTER);
    Label username=new Label("Username:");
    username.setStyle("-fx-text-fill:black;"
            + "-fx-font-weight:bold;");
    TextField tf=new TextField();
    Label password=new Label("Password:");
    password.setStyle("-fx-text-fill:black;"
            + "-fx-font-weight:bold;");
    PasswordField pf=new PasswordField();
    Button btn=new Button("Register");
    Label log=new Label("Already have an account?");
    log.setStyle("-fx-text-fill:black;");
    Button loginbutton=new Button("Login");
    GridPane gp=new GridPane();
     Image image = new Image(
getClass().getResource("Online Examination System Banner.png").toExternalForm());
BackgroundImage bg = new BackgroundImage(
    image,
    BackgroundRepeat.NO_REPEAT,
    BackgroundRepeat.NO_REPEAT,
    BackgroundPosition.CENTER,
    new BackgroundSize(1, 1, true, true, false, true));
gp.setBackground(new Background(bg));
    gp.add(title, 0, 0,2,1);
    gp.add(username,0,1);
    gp.add(tf, 1, 1);
    gp.add(password, 0, 2);
    gp.add(pf, 1, 2);
    gp.add(btn, 1, 3);
    gp.add(log,0,4);
    gp.add(loginbutton, 1, 4);
   //
    gp.setVgap(10);
    gp.setGridLinesVisible(false);
    gp.setAlignment(Pos.CENTER);
        MenuBar mn = new MenuBar();
  btn.setOnAction(b -> {

    if (tf.getText().isEmpty()||pf.getText().isEmpty()) {

        Alert alert = new Alert(Alert.AlertType.WARNING);

        alert.setTitle("Registeration fail");
        alert.setHeaderText(null);
        alert.setContentText("Please enter Username and Password!");

        alert.showAndWait();

         } 
    else

        home(stage);

     });
    loginbutton.setOnAction(e -> {

    if (tf.getText().isEmpty()||pf.getText().isEmpty()) {

        Alert alert = new Alert(Alert.AlertType.WARNING);

        alert.setTitle("Login Error");
        alert.setHeaderText(null);
        alert.setContentText("Please enter Valid Username and Password!");

        alert.showAndWait();

        } 
    else 

        home(stage);

    });
  
 
    EventHandler<MouseEvent>ev=new EventHandler<MouseEvent>(){
        @Override
        public void handle(MouseEvent t) {
        home(stage);
        }};
   
    loginbutton.addEventHandler(MouseEvent.MOUSE_CLICKED, ev);
     EventHandler<MouseEvent>v=new EventHandler<MouseEvent>(){
        @Override
        public void handle(MouseEvent t) {
        home(stage);
        }};
    btn.addEventHandler(MouseEvent.MOUSE_CLICKED, v);
     Scene sc=new Scene(gp,700,500);
    stage.setScene(sc);
    stage.show();
      };
   
public void home(Stage stage){
    

    BorderPane root = new BorderPane();

    // Background
    root.setStyle("-fx-background-color: #F4F7FB;");

    // Header
    HBox header = new HBox(30);
    header.setPadding(new Insets(20));
    header.setAlignment(Pos.CENTER);

    Label logo = new Label("ONLINE EXAMINATION");
    logo.setStyle(
        "-fx-font-size: 22px;" +
        "-fx-font-weight: bold;" +
        "-fx-text-fill: #243B64;"
    );

MenuBar menuBar = new MenuBar();

Menu home = new Menu("Home");
Menu about = new Menu("About");
Menu courses = new Menu("Courses");
Menu contact = new Menu("Contact");
Menu profile = new Menu("profile");
MenuItem logout=new MenuItem("Logout");
MenuItem change=new MenuItem("change password");
profile.getItems().addAll(logout,change);
menuBar.getMenus().addAll(home, about, courses, contact,profile);

root.setTop(menuBar);

    VBox center = new VBox(20);
    center.setAlignment(Pos.CENTER);

    Label welcome = new Label("Welcome to Online Examination");
    welcome.setStyle(
        "-fx-font-size: 32px;" +
        "-fx-font-weight: bold;" +
        "-fx-text-fill: #243B64;"
    );

    Button getStarted = new Button("GET STARTED");

    getStarted.setStyle(
        "-fx-background-color: #3478D4;" +
        "-fx-text-fill: white;" +
        "-fx-font-size: 16px;" +
        "-fx-font-weight: bold;" +
        "-fx-padding: 12 30;" +
        "-fx-background-radius: 8;");
    
    getStarted.setOnAction(e ->course(stage));
    center.getChildren().addAll(welcome, getStarted);
     root.setCenter(center);

    // Footer
    Label footer = new Label(
        "© 2026 Online Examination System | All Rights Reserved"
    );

    footer.setPadding(new Insets(20));
    footer.setStyle("-fx-text-fill: gray;");

    root.setBottom(footer);

    // Display page
    Scene scene = new Scene(root, 900, 600);

    stage.setTitle("Online Examination System");
    stage.setScene(scene);
    stage.show();
}
   
   public static void main(String[] args) {
        launch(args);
    }

    public void course(Stage stage) {
     
      try
      {
        BorderPane root = new BorderPane();
        root.setStyle("-fx-background-color: #f4f8ff;");
        
        Label title = new Label("Select Your Course");
        title.setStyle(
            "-fx-font-size: 30px;" +
            "-fx-font-weight: bold;" +
            "-fx-text-fill: #003b80;");

        Button java= new Button("Java");
        Button web= new Button("Web");
        Button os = new Button("operating system");
        Button au = new Button("Automata");

        Button[] courses = {os,au,java,web};

        for (Button b : courses) {
            b.setPrefSize(250, 65);
            b.setStyle(
                "-fx-background-color: #0755b5;" +
                "-fx-text-fill: white;" +
                "-fx-font-size: 16px;" +
                "-fx-font-weight: bold;" +
                "-fx-background-radius: 10;");
        }

        VBox center = new VBox(25, title,os,au,java,web);
        center.setAlignment(Pos.CENTER);

        root.setCenter(center);
        
        Scene scene = new Scene(root, 900, 600);

        stage.setTitle("Course Selection");
        stage.setScene(scene);
        stage.show();
  
      }catch(Exception ex){
            System.out.println("this is exception  class of course method");  
      }
} 
} 

